```



-- === Pseudo Code === --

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


-- === Memory layout === --

TERMS:

      Loc    | Model    | Type      |
    +======+ +==========+===========+
n1: | A_n1 | | 0 |  17  | Nothing   |
    +------+ +---+------+-----------+
n2: | A_n2 | | 1 | A_l1 | Nothing   |
    +------+ +---+------+-----------+
n3: | A_n3 | | 2 | A_x1 | Just A_n1 |
    +------+ +---+------+-----------+

LINKS:

    | Loc  | Src  | Src  | 
    +======+======+======+
n1: | A_l1 | A_n1 | A_n1 |
    +------+------+------+
n2: | A_l2 | A_n2 | A_n2 |
    +------+------+------+
n3: | A_l3 | A_n2 | A_n2 |
    +------+------+------+

Dynamic structs:

x1: | ... |



```