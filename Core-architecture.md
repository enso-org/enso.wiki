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
type instance Layer.Cons   Source        = Term
type instance Layer.Layout Source layout = Layout.Get Source layout
instance Layer.Initializer Source
```

First, we create a phantom type `Source`, so we could use it to access the layer. Next, we define the content of the layer. The `Layer.Cons` have to be a data constructor parametrized with layout shape. In this case it is a `Term`. `Layer.Layout` defines the layout transformation. Its result will be applied to `Layer.Cons`. Here we just tell that if we access the `Source` layer, we will get a `Term`, which shape is a sub-shape named `Source` of the original `layout`. The `Layer.Initializer` class allows us to define how a layer should be initialized when creating a component. You can use either static or dynamic initialization. Static initialization is very fast. It caches all static initializers in a memory chunk and uses a single `memcpy` to initialize all static layers when creating a `Component`. The dynamic initializations allows you to run custom `IO` function every time a component is created. If no initializers are provided explicitly, the layers are not initialized at all. In this case this is a desired behavior, because the link constructor will fill them instantly.