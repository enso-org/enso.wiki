### Code layout 

* Indentations are always 4 spaces, no tabs are allowed.
* Lines of code should not end with any empty spaces (most editor make it automatically for you)

### Code alignment
* Try to align parts of expressions, which are vertically similar. This rule is used in all the examples in this document, so you can easily see how it is done in practice. To grasp the idea fast, consider:
  ```
  people   <- getAllPeople <$> worlds
  names    <- getName      <$> people 
  surnames <- getSurnames  <$> names
  ```

### Data type definitions
  * Always generate Lens instances for single constructor data types.
  * Never generate Lens instances for multi-constructor data types.
  * If it is possible and logically correct, always derive following instances for your data types: `Show`, `Eq`, `Ord`, `NFData `

  * Write single constructor data types with unnamed fields within a single line:

    ```
    data Rectangle = Rectangle Double Double deriving (Show)
    ```
  
  * Write single constructor data types with named fields in multiple lines

    ```
    data Rectangle = Rectangle
        { _width  :: Double
        , _height :: Double
        } deriving (Show)
    makeLenses ''Rectangle
    ``` 

    You can also use more compact form if you declare many connected data types

	```
    data Rectangle = Rectangle { _width  :: Double, _height :: Double } deriving (Show)
    data Circle    = Circle    { _radius :: Double                    } deriving (Show)
    data Line      = Line      { _begin  :: Point , _end :: Point     } deriving (Show)
    makeLenses [''Rectangle, ''Circle, ''Line]
    ``` 

  * Write multiple constructor data types with unnamed fields in multiple lines:
     
    ```
    data Shape 
        = Circle Double 
        | Rectangle Double Double
        deriving (Show)
    ```

  * Do not use names when writing multiple constructor data types. If you want to name your fields it is much better to create bundle of data types like:

    ```
    data Circle    = Circle    { _radius :: Double                    } deriving (Show)
    data Rectangle = Rectangle { _width  :: Double, _height :: Double } deriving (Show)
    data Shape
      = ShapeCircle    Circle
      | ShapeRectangle Rectangle
      deriving (Show)
    makeLenses ''[Circle, Rectangle]
    ```