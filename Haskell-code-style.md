### Code layout 

* Indentations are always 4 spaces, no tabs are allowed.
* If you've got multiple

### Code alignment
* Try to align parts of expressions, which are vertically similar. This rule is used in all the examples in this document, so you can easily see how it is done in practice. To grasp the idea fast, consider:
```
people   <- getAllPeople <$> worlds
names    <- getName      <$> people 
surnames <- getSurnames  <$> names
```

* Data type definitions
  * Single constructor data types with unnamed fields:

    ```
    data Rectangle = Rectangle Double Double deriving (Show)
    ```
  
  * Single constructor data types with named fields:

    ```
    data Rectangle = Rectangle
        { _width  :: Double
        , _height :: Double
        } deriving (Show)
    ``` 

  * Multiple constructor data types with unnamed fields:
    
    ```
    data Shape = Circle Double | Rectangle Double Double deriving (Show)
    ```
    or 
    ```
    data Shape 
        = Circle Double 
        | Rectangle Double Double
        deriving (Show)
    ```