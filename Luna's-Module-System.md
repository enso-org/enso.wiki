# Modules
Modules mean a lot of different things to a lot of different people. Some people think of them as just units of code, while in the ML style they can become first-class language constructs. In an ideal world, modules provide groupings of code, abstraction, and 

## The Discussion
The discussion here revolves around _what_ we want the Luna module system to be. Do we want first-class modules? If so, what roles should they fill? Can they replace the need for interfaces (typeclasses) through being parametric? The key questions to consider:
 
- **Modules and Imports:** What should the syntax be? How do we do imports using whatever kind of module we decide on?
- **Module Methods:** Effectively free functions in module scope, how do we want these to interact with Luna? Should we allow them, or should we relegate them to object methods. 
- **Extension Methods:** How do we want these to interact with the module system? Uniform Function-Call Syntax?

## Resources for Discussion
This section aims to provide a number of resources with summaries to aid in the discussion of Luna Modules.

### OCaml Modules
Modules in OCaml, unlike Haskell, are [first-class language constructs](https://realworldocaml.org/v1/en/html/first-class-modules.html). The module language is able to work with types and values, while the term language cannot work with modules. This means, that while the modules are first-class language constructs, there is an artificial barrier to expression in OCaml's module system. 

The main features of this module system are:

- Separation of `signatures` and `modules`.
- Modules in OCaml are implementations that satisfy a signature. Bundled together, they produce a first-class model. 

However, the design of OCaml modules leaves much to be desired, with the separation between module and term languages that doesn't need to exist. This separation also has concerns when it comes to dependent types, as modules being first-class means that they should be able to be computed, much like `Type`s.

### 1ML and First-Class Modules
Andreas Rossberg's [1ML](https://people.mpi-sws.org/~rossberg/1ml/) is a reimagining of ML starting from the concept of first-class modules, thereby avoiding the level mismatch found in OCaml between the module and term languages. It can be thought of as a thin syntactic sugar over System-F-Omega, but it provides a number of useful and interesting points that can inform our modules effort:

- 

### Idris Interfaces and Module System
Idris, arguably, is a language that didn't get modules right. Instead of providing a unified concept to handle abstraction and namespacing, it instead provides separate module and interface systems. This is not to say, however, that it has nothing interesting to say about a first-class module system:

- Idris allows for interface implementation disambiguation. This means that, unlike in Haskell, it is possible to implement an interface (typeclass) multiple times for a type (e.g. multiply and add monoids for `Integer`). 

### Rust Modules

## Uses of the Module System
In Luna, the module system can fulfil the roles of:

- Namespacing (`import Foo.Bar ... Foo.Bar.baz`): This means it has a way to store collections of identifiers in a fashion that restricts access to them. These identifiers can be values, types, functions, metafunctions (in the future), etc.
- Abstraction (`foo : (Foo.Quux a) => a -> a`): Much like a Haskell Typeclass, Rust Trait or Idris Interface, these allow for (parametric) polymorphism over a range of types. 
- Generic Implementations: It should be possible to parametrise a module over a type, allowing one to swap the underlying implementation of a module (much akin to Backpack with GHC letting you use `String` and `Text` interchangeably via a signature).  

## Thoughts
This section is just a dumping ground for points of discussion:

- We don't want to have the same restriction as Haskell where only one implementation of a typeclass can exist for a type. We should allow specialisation at the call site if ambiguous. For example, two implementations of `monoid` for `Integer` (`IntegerAdd` and `IntegerMult`) can be chosen between as follows `foldl (+) mempty@IntegerAdd foo` (using a faux-type-applications syntax here to illustrate the point). 
- It could be useful to allow imports into scopes other than global. In such cases, the modules would only be available in the scope of the import declaration:
    
    ```
    class Foo:
        import Bar
         
        Bar.baz
    ```
- Default definitions are important to whatever the Luna equivalent to Interfaces/Typeclasses/Signatures is. 
- How do we want module extensions to work? Similar to typeclasses being restricted to types that match a given typeclass, `module Foo.Bar a` could be restricted to `module Foo.Bar (Eq a) => a` instead.  
- We want to be able to parametrise modules over (a) type(s) such that an appropriate implementation can be selected at runtime (e.g. A module `String` with implementations `FastString`, `Text`, etc).