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
n3.type = Just l1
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
n3: | A_n3 || 2 | A_x1 | Just A_l1 |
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

`x1` is a C++'s `std::deque` containing two elements:
```
     +------+------+
x1:  | A_l1 | A_l2 +
     +------+------+
```

### Visualization

The above structs will have the following structure:
![Luna Graph Overview](https://user-images.githubusercontent.com/3109645/37530518-0dfe6ee2-293a-11e8-8f55-45c8c7e5bf22.png)

For simplicity's sake, the `x1` set was omitted, but it is not conceptually different from the other entities with respect to the way we are processing it.

# SubIR

Let us assume that we have two types of components: nodes and links. If we need to add other types of nodes, the implementation will trivially follow from the design outlined below.

### Nodes

Nodes comprise several layers, but to focus the attention we will only be using three (any other should be handled in an analogous fashion):

* **Model:** describes the structure of the node. Contains a tag, telling us what the node is (so that we can later instantiate the right type when re-creating the node) and possibly many fields, which can be one of the three:
    * an `Int`, containing a value that may for example be an id or an integer-encoded string
    * a pointer (`Ptr`) with an address of an associated `Link`
    * a collection of pointers to `Links`: this may be any of the storable collections, most likely one of the wrappers for the C++ collections (`Data.IntSet.Cpp`, `Data.IntList.Cpp`, `Data.IntMap.Cpp`)

* **Successors:** an auxiliary layer, containing the references to the links (which are otherwise anchored in the target node).

* **Type:** a reference to a `Link` pointing to the node containing the node's type. Note that this actually is a special case of the above.


### Layout after serialization

Once we extract the IR subgroup, we'd like to save it in a continuous and compact fragment of memory.  One additional constraint when laying out the memory is that the nodes, links and the C++ collections be in three non-interweaving groups. This allows us to store them compactly (not storing each individual offset for the structs of the same size).

Additionally, we want the chunk of the memory to be portable, that is: we want to be able to copy it to a new location and expect all the pointers to be valid. To achieve that, we will not be storing pointers (absolute memory addresses) but rather the offsets relative to the first element of the chunk. Later, when we move the whole block into a new location, we can just add this new location to each offset and end up with valid pointers.

All in all, we'd like to end up with a layout like the following:
```
+--------++------+------+------++-------+--------+-------++--------------++----++
| header ||  l1  |  l2  |  l3  ||  n1   |   n2   |  n3   || structs_info || x1 ||
+--------++------+------+------++-------+--------+-------++--------------++----++
Off:  0      H       H+L   H+2L   H+3L    H+3L+N   H+3L+2N     H+3L+3N     H+3L+3N+S

where H = sizeOf(header), L = sizeOf(Link), N = sizeOf(node), S = sizeOf(structs_info)
```

Note that the order in which links and nodes are placed doesn't matter, as long as they are in two groups and all links come before all nodes (this requirement is due to the algorithm we use to serialize the SubIR, see below).

We need to create a "chunk header" and place it before any nodes in the memory, so that later, while deserializing, we can re-create the exact same graph we had before. One possible format is the following:

* size of the whole memory block
* number of nodes
* number of links
* size of a node
* size of a link

so its size would be `5 * sizeOf(Int)`. This will allow us to know where to start looking for each entity. Note that we will be storing a node as a whole: not separating the layers in any way. 

We also need information on the C++ containers we are appending to the memory. They are of varying sizes, so one reasonable format of the C++ header would be simply a list of sizes of each struct. This will have varying sizes, but they will remain constant throughout the whole serialization process, so that's not an issue.

### Serialization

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

### Deserialization

The deserialization process is fairly simple, as we are not re-attaching pointers in any way:
* copy the chunk into a new memory location (`newPtr`)
* traverse the new chunk, starting from `newPtr`:
    * parse the header to know the number of links, nodes and C++ containers
    * for each link/node/container `obj`:
        * for any pointer (offset) `p` inside `obj` do `p := newPtr + p`
        * use the objects `Storable` instance to reify the right `IR` struct.