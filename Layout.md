## Layout

There are _columns_, _rows_ and _grid_ layout options.

_Fraction_ and _Absolute_ properties for ratio sizing and fixed absolute dimensions respectively.

Example 1: 

```fsharp
let view =
  columns [ Fraction 40; Fraction 60 ] [
    panel [] []

    rows [ Absolute 5; Fraction 100 ] [
      panel [] []
      panel [] []
    ]
  ]
```

[[images/columns-rows-layout.png]]

Example 2:

```fsharp
let view =
  grid 
    [ Fraction 40; Fraction 60 ]
    [ Absolute 5; Fraction 100 ] 
    [ [ panel [] []; empty ]
      [ empty; panel [] [] ] ]
```

[[images/grid-layout.png]]

Specification:

```fsharp
type LayoutProps =
  | Absolute of size: int
  | Fraction of value: int
```

```fsharp
val columns:
  props: LayoutProps list ->
    subs: (View.Region -> View.ViewTree) list ->
    region: View.Region -> View.ViewTree

val rows:
  props: LayoutProps list ->
    subs: (View.Region -> View.ViewTree) list ->
    region: View.Region -> View.ViewTree

val grid:
  columnsProps: LayoutProps list ->
    rowsProps: LayoutProps list ->
    grid: (View.Region -> View.ViewTree) list list ->
    region: View.Region -> View.ViewTree
```

## Region

_Regions_ can be used for fine-tuned layout.

Example:

```fsharp
let view =
  region [ Width 10; Height 3; Align Center ] [
    panel [ BorderStyle Rounded ] [
      text [] (DateTime.Now.ToString "HH:mm:ss")
    ]
  ]
```

[[images/region.png]]


Specification:
```fsharp
type Align =
  | Top
  | Bottom
  | Right
  | Left
  | Center
  | TopRight
  | TopLeft
  | BottomRight
  | BottomLeft

type Margin =
  | Top of size: int
  | Bottom of size: int
  | Right of size: int
  | Left of size: int

type RegionProps =
  | Width of size: int
  | Height of size: int
  | Align of Align
  | Margin of Margin
```

```fsharp
val region:
  props: RegionProps list ->
    subs: (View.Region -> View.ViewTree) list ->
    region: View.Region -> View.ViewTree    
```