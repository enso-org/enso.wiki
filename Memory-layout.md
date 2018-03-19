This document describes the memory layout of the new Luna Core structs as well as the algorithm for extracting and serializing IR subgroups (Sub IR).

## Code

Consider the following pseudocode:
```
data Foo = Foo Int
data Bar = Bar Link
data Baz = Baz (List Link)

n1 = Foo 17
n2 = Bar l1
l1 = Link n1 n2
n3 = Baz $ List [l2,l3]
l2 = Link n1 n3
l3 = Link n2 n3

n1.type = Nothing
n2.type = Nothing
n3.type = Just n1   -- according to what I've learned, this would be disallowed
```

## Memory Layout

The code above will result in the following memory layout:

### Terms
```
    +------++----------+-----------+
    | Loc  || Model    | Type      |
    +======++==========+===========+
n1: | A_n1 || 0 |  17  | Nothing   |
    +------++---+------+-----------+
n2: | A_n2 || 1 | A_l1 | Nothing   |
    +------++---+------+-----------+
n3: | A_n3 || 2 | A_x1 | Just A_n1 | -- same: reference to n1 disallowed
    +------++---+------+-----------+
```

### Links

```
    +------++------+------+
    | Loc  || Src  | Tgt  | 
    +======++======+======+
n1: | A_l1 || A_n1 | A_n2 |
    +------++------+------+
n2: | A_l2 || A_n1 | A_n3 |
    +------++------+------+
n3: | A_l3 || A_n2 | A_n3 |
    +------++------+------+
```

### Dynamic structs

`x1` is a C++'s `std::set` containing two elements:
```
     +------+------+
x1:  | A_l1 | A_l2 +
     +------+------+
```

# SubIR

To focus the attention a bit, let us assume that we have two types of components: nodes and links. If we need to add other types of nodes, the implementation will trivially follow from the design outlined below.

### Nodes

Nodes comprise several layers, but to focus the attention we will only be using three (any other should be handled in an analogous fashion):

* **Model:** describes the structure of the node. Contains a tag, telling us what the node is (so that we can later instantiate the right type when re-creating the node) and possibly many fields, which can be one of the three:
    * an `Int`, containing a value that may be and id or an integer-encoded string
    * a pointer (`Ptr`) with an address of an associated struct
    * a collection of pointers: this may be any of the storable collections, most likely one of the wrappers for the C++ collections (`Data.IntSet.Cpp`, `Data.IntList.Cpp`, `Data.IntMap.Cpp`)

* **Successors:** an auxiliary layer, containing the references to the links (which are otherwise anchored in the target node).

* **Type:** a reference to the node containing the node's type. Note that this is a special case of the above.


### Layout after serialization

Once we extract the IR subgroup, we'd like to save it in a continuous and compact fragment of memory. The main challenge is traversing and serializing the graph in the right order, so that we serialize each struct only once. One way of doing that is by topologically sorting the graph, so that we can know which node comes before which.

One additional constraint when laying out the memory is that the nodes and links be in two non-interweaving groups. This makes sense, as it will allow us to store them more compactly (not storing each individual offset).

All in all, we'd like to end up with a layout like the following:
```
+--------++----+----+----++----+----+----++--------------++----++
| header || n3 | n2 | n1 || l1 | l2 | l3 || structs_info || x1 ||
+--------++----+----+----++----+----+----++--------------++----++
```
It is sorted in a right-to-left order, because when we lay a node, we would like to make sure that all of its children are already in the memory, so that we can get their addresses. If you look at the picture below, you'll notice that the pointers actually do form a cycle: this means we cannot simply top-sort the pointers themselves. Instead, we sort the nodes with regard to links, which are guaranteed not to form a cycle. (Not really: we won't, look below).
![Luna Graph Overview](https://user-images.githubusercontent.com/3109645/37530518-0dfe6ee2-293a-11e8-8f55-45c8c7e5bf22.png)

We need to create a "chunk header" and place it before any nodes in the memory, so that later, while deserializing, we can re-create the exact same graph we had before. One possible format is the following:

* size of the whole memory block
* number of nodes
* number of links
* size of a node
* size of a link

so its size would be `5 * sizeOf(Int)`. This will allow us to know where to start looking for each entity. Note that we will be storing a node as a whole: not separating the layers in any way. 

We also need information on the C++ containers we are appending to the memory. They are of varying sizes, so one reasonable format would be simply a list of sizes of each struct.

**EDIT:**
After giving it some thought, I'm afraid topological sorting will have no benefits in this use case. Even though the links do form a DAG, it doesn't matter. What matters are the pointers, which form cycles. As we'll be adding more layers, will keep adding more cycles to the tangled spaghetti of pointers we already have (In the diagram above note that you can get from `n1` to `n2` and back only following the arrows and same for any other pair of nodes).

**EDIT 2:**
After I've learned that we actually never allow the nodes to keep pointers to anything other than links, the landscape has changed once again. This gives rise to a new (and arguably more efficient) way of serialization.

The algorithm would be as follows:
* Allocate a chunk of memory large enough to contain all the header, nodes, links and all the additional data structures and do some initial setup:
    * Create the `header` as described above.
    * Create the C++ structs header, also as described above.
* Put all the links in memory, one after another. After placing each link, record its (old -> new) address mapping in a the memory map.
* One by one, copy the nodes into memory. For each node `n`, do the following:
    * Actually copy the node into the next free slot in the memory.
    * For each of the node's C++ structs, copy it into the C++-structs section of the new memory and change the pointers on `n` to reflect the copying.
    * For each of its outgoing links:
        * Get the new address of this link: we'll call it `l`.
        * Set the `Src` field of `l` to point to the new address of `n`.
        * Set the reference in `n` to point to `&l`
    * For each of its incoming links:
        * Get the new address of this link: `l`.
        * Set the `Tgt` field of `l` to point to the new address of `n`.
        * Set the reference in `n` to point to `&l`
* The links-memory-addresses map can be safely disposed of and we're done.

### Algorithm run

In the example above we would do the following:

* Allocate memory:
    * Allocate (S = sizeOf(header) + 3 * sizeOf(link) + 3 * sizeOf(node) + sizeOf(C++-header) + sizeOf(c++-1-elem-set)) -> memBlockPtr.
    * Create an empty map `memMap` of type `Map (Ptr ()) (Ptr ())`.
    * Construct the header: `{ total_size = S, numNodes = 3, numLinks = 3, sizeOfNode = sizeOf(node), sizeOfLink = sizeOf(link) }`
    * Construct the C++ header and put it into the memory at `cppHeaderPtr = memBlockPtr + (numNodes * sizeOfNode + numLinks * sizeOfLink + sizeOf(header))`. Let `cppPtr = cppHeaderPtr + sizeOf(cppHeader)`.
* Put the links `l1`, `l2` and `l3` into the memory, recording their new addresses as we did with pointers:
    `memMap == { &l1: &new_l1, &l2: &new_l2, &l3: &new_l3 }`.
* Put the nodes into the memory:
    * put `n1` into memory at address `new_n1_addr`. It has no incoming links and no C++ references, but it has outgoing links `l1` and `l3`:
        * let `new_l1_addr = memMap[&l1]` and `new_l3_addr = memMap[&l3]`.
        * `new_l1_addr->Src = new_n1_addr` and `new_l3_addr->Src = new_n1_addr`.
        * `new_n1_addr->succ[0] = new_l1_addr` and `new_n1_addr->succ[1] = new_l3_addr`.
    * put `n2` into memory at address `new_n2_addr`. It has one incoming and one outgoing link and no C++ structs. Handle outgoing link analogously as above. For the incoming link `l1`:
        * let `new_l1_addr = memMap[&l1]`.
        * `new_l1_addr->Tgt = new_n2_addr`.
        * `new_n2_addr->model[0] = new_l1_addr`.
    * put `n3` into memory at address `new_n3_addr`. It has no outgoing links, two incoming links (`l2`, `l3`) and a reference to a C++ list `x1`. Before we handle  the outgoing links (same as above) we need to copy the contents of `x1` to the memory pointed to by `cppPtr` and set `&x1` to point to the same address as `cppPtr`.

That should leave us with a continuous block of memory ready to be saved to disk or moved.