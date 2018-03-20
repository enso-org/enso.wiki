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

Let us assume that we have two types of components: nodes and links. If we need to add other types of nodes, the implementation will trivially follow from the design outlined below. All of the component types should be treated equally, i.e. no assumptions should be made about any type of a component other than it being composed of several layers, each containing an `Int`, a pointer to another component or a group of pointers to other components.

### Nodes

Nodes comprise several layers, but to focus the attention we will only describe a few (they idea is always the same, this is just to provide an example):

* **Model:** describes the structure of the node. Contains a tag, telling us what the node is (so that we can later instantiate the right type when re-creating the node) and possibly many fields, which can be one of the three:
    * an `Int`, containing a value that may for example be an id or an integer-encoded string
    * a pointer (`Ptr`) with an address of an associated component (most likely a `Link` or a `Group` but not necessarily)
    * a collection of pointers to components: this may be any of the storable collections, most likely one of the wrappers for the C++ collections (`Data.IntSet.Cpp`, `Data.IntList.Cpp`, `Data.IntMap.Cpp`)

* **Successors:** an auxiliary layer, containing the references to the links (which are otherwise anchored in the target node).

* **Type:** a reference to a `Link` pointing to the node containing the node's type.

* **Group:** a layer used for grouping the nodes together: it is a wrapper over a bunch of pointers to nodes. Also, whenever a node is a member of a group, its model will keep the pointer to this group.

### Layout after serialization

Once we extract the IR subgroup, we'd like to save it in a continuous and compact fragment of memory.  One additional constraint when laying out the memory is that the nodes, links and the C++ collections be in non-interweaving groups. This allows us to store them compactly (not storing each individual offset for the structs of the same size).

Additionally, we want the chunk of the memory to be portable, that is: we want to be able to copy it to a new location and expect all the pointers to be valid. To achieve that, we will not be storing pointers (absolute memory addresses) but rather the offsets relative to the first element of the chunk. Later, when we move the whole block into a new location, we can just add this new location to each offset and end up with valid pointers (modulo splitting that into a different chunk for each component type; more on that later).

As later, when deserializing, we will be re-attaching the pointers, we need to know where they are. We could use `Storable` instances, but there is a more efficient way: we will store a bit vector adjacent to the newly allocated chunk. N-th bit in the vector will signify whether there is a pointer with offset `N` in the newly-serialized chunk.

**Important:** keep in mind that whenever we are talking about offsets, the unit is actually `sizeOf(int)`! To get the offset in bytes, multiply it by `sizeOf(int)`.

All in all, we'd like to end up with a layout like the following:
```
+--------++------+------+------++-------+--------+-------++-------+ +--------
| header ||  l1  |  l2  |  l3  ||  n1   |   n2   |  n3   ||   x1  | | mask...
+--------++------+------+------++-------+--------+-------++-------+ +--------
Off:  0      H       H+L   H+2L   H+3L    H+3L+N  H+3L+2N  H+3L+3N

where H = sizeOf(header), L = sizeOf(Link), N = sizeOf(node)
```
(Ideally, we would like to make the mask adjacent to the vector so that we will only have one pointer, but that's not crucial to the algorithm).

Note that the order in which the components are placed doesn't matter as long as they are in two groups and all links come before all nodes (this requirement is due to the algorithm we use to serialize the SubIR, see below).

We need to create a "chunk header" and place it before any nodes in the memory, so that later, while deserializing, we can re-create the exact same graph as we had before. One possible format is the following:

* size of the whole memory block
* number of different component types
* for each component type: the number of those components
* for each component type: size of the components of the given type

so its size would be `2 * (1 + numComponents) * sizeOf(Int)`. This will allow us to know where to start looking for each entity. Note that we will be storing each component as a whole: not separating the layers in any way. 

We also need information on the C++ containers we are appending to the memory. They may be of varying sizes, but we will be treating the pointers they contain as any other pointer, so they don't require any special headers or information. We will be storing them after all of the components.

### Serialization

The algorithm would be as follows:
* Allocate a chunk of memory large enough to contain the header, all of the components and all the additional data structures and do some initial setup (create the `header` as described earlier). Let's call it `newMem`.
* Allocate a `Boolean` vector with the number of elements equal to the size of `newMem` block (recall that the unit is `sizeOf(int)`). Let's call it `ptrsMask`.
* Create an empty map: `memMap :: Map (Ptr ()) (Ptr ())`.
* For each component `c`:
    * Copy it into the next free slot in the memory.
    * Record this change in the `memMap` (add an (`old_c_addr`, `new_c_addr`) pair to `memMap`).
    * For each pointer field of `c` set the corresponding elements of the boolean vector to `True`
    * For each of the component's C++ structs, copy it into the C++-structs section of the new memory and change the pointers on `c` to reflect the copying.
* Pass through `newMem` and whenever we see a pointer (we will know a field is one when the corresponding `ptrsMask` cell will be set to `True`, replace it with the result of mapping this pointer with `memMap`.
* We're done!

### Layout after deserialization

The important requirement is that while deserializing, we do only a `memcpy` with some additional bookkeeping: we need to avoid juggling pointers and copying structs. We would like to keep the layout of the serialized struct, but split it into a separate memory block for each type of component. This is because we will need to have control over the components we "reify", i.e. manage them with a memory manager. We couldn't do that if they were crammed in a continuous space.

#### Trick
As settled above, we are saving offsets instead of pointers. But the offsets are relative to the beginning of the whole chunk. If we split the components by type, how do we know the offset relative to this component's memory chunk? And how do we do so without storing, with each offset, the type of the component?

We know (from the `header` where the regions for each component start and end. This means we can create a mapping like this:
```
{ [0..128) -> Terms, [128..512) -> Links, [512..END) -> Groups}
```
so for each offset, we can determine the type of component it points to.

We can also construct a mapping like this:
```
{ Terms -> #addr_of_term_chunk, Links -> #addr_of_link_chunk, Groups -> #addr_of_group_chunk }
```
which means for each type of component, we know where we will be deserializing it to.

Composing the two, for each offset we know where is the initial address of the block it is supposed to point to. What we need to do then is to calculate the offset from the beginning of this types block: it is simply a matter of subtracting the offset of the start of the block from the absolute offset.

A simple example, re-using the sample mappings above: say the offset from the beginning of the serialized memory chunk is 156. We know that this belongs to the `Links` segment, because its offset is between 128 and 512. This means, that the offset from the beginning of the `Links` segment is 156 - 128 = 26. If the start of the `Links` memory chunk we are deserializing to is `#links_addr`, then the address we need to point the pointer to will be `#links_addr + 26`.

We shall call this function `getBlockOffset`.

### Deserialization

The deserialization process is fairly simple, as we are not re-attaching pointers in any way:
* allocate a new chunk of memory for each component type (C++ structs require some more handling)
* for each type of components, copy their region into their corresponding new chunk
* traverse each new chunk in the order they were laid out in memory and for each pointer replace its target with the result of calling `getBlockOffset` on that pointer.
* handle the C++ structs: the implementation details are beyond the scope of this wiki. One thing to keep in mind is that we need to re-inject them into C++-managed memory again to avoid any leaks. Also, ideally, we would like to do so with a single `memcpy` and a simple cast.