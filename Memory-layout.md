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
n3.type = Just n1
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
n3: | A_n3 || 2 | A_x1 | Just A_n1 |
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
+----+  +----+----+----++----+----+----++
| x1 |  | n3 | n2 | n1 || l1 | l2 | l3 ||
+----+  +----+----+----++----+----+----++
```
It is sorted in a right-to-left order, because when we lay a node, we would like to make sure that all of its children are already in the memory, so that we can get their addresses. If you look at the picture below, you'll notice that the pointers actually do form a cycle: this means we cannot simply top-sort the pointers themselves. Instead, we sort the nodes with regard to links, which are guaranteed not to form a cycle. 
![Luna Graph Overview](https://user-images.githubusercontent.com/3109645/37530518-0dfe6ee2-293a-11e8-8f55-45c8c7e5bf22.png)

A reasonable question to ask is: 'what do we do with the cycles in pointers'? The answer is: we record the out-of-topological-order changes in pointer addresses in a map. Once we have processed a node completely, we may remove from the map all the entries its processing has introduced. This would mean that a map will never contain more entries than the largest number of out-edges of a node.

If a node contains a reference to a collection of pointers, we process it just as we would one pointer, simply making more recursive calls of the function that will traverse the graph in reverse-topological-order.

### The algorithm run example

Re-using the example above: the topological order is `n1 -> n2 -> n3`, which means we will be processing the nodes in direction: `n3 -> n2 -> n1`. Now, the steps are the following:

1. Allocate a chunk of memory large enough to hold: 3 nodes, 3 links and a 2-element set.
2. Start with node `n3`. Copy it to the chunk of new memory.
3. Get all the in-links of `n3`: `l2` and `l3`. For each of them, set its `Tgt` to the new address of `n3`.
4. TBC