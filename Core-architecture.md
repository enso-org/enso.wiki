# Components
[Component](https://github.com/luna/luna-core/blob/master/core/src/OCI/IR/Component.hs) is the most basic entity the compiler structures are build upon. The most common components are IR nodes and links between them. 

## Structure

Component is implemented as a simple memory pointer.

```haskell
newtype Component comp layout = Component SomePtr
```

Component's parameters define its look and feel. The `comp` parameter denotes what a component actually is, while layout defines the internal structure of the component. To better understand how it works, let's see how [Term](https://github.com/luna/luna-core/blob/master/core/src/Luna/IR/Component/Term/Class.hs) and [Link](https://github.com/luna/luna-core/blob/master/core/src/Luna/IR/Component/Link/Class.hs) components are defined (note that the actual definition uses `TemplateHaskell` to generate much of the needed boilerplate:

```haskell
data Terms
type Term a = Component Terms a

data Links
type Link a = Component Link a
```

## Layers

Every component contains data chunked into [Layers](https://github.com/luna/luna-core/blob/master/core/src/OCI/IR/Layer.hs). Each layer is type-indexed by some associated phantom type. For example, the `Link` component uses [Source and Target](https://github.com/luna/luna-core/blob/master/core/src/Luna/IR/Component/Link/Class.hs) layers pointing to terms. You can attach your custom data to components on demand by using pass manager tools (described in following chapters). The definition of a layer is straightforward:

```haskell
data Source
type instance Layer.Data Source layout = Term (Layout.Get Source layout)
instance Layer.Initializer Source
```

First, we create a phantom type `Source`, so we could use it to access the layer. Next, we define the content of the layer, which in this case is a `Term`. As noted earlier, `Term` is parametrized with `layout` type variable, which denotes its shape. Here we just tell that if we access the `Source` layer, we will get a `Term`, which shape is a sub-shape of the original `layout`.