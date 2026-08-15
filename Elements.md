## Elements

### Panel

Panel is like a region with a border.

Example:

```fsharp
let view = 
  region [ Width 40; Height 10; Align Center ] [
    panel [ BorderStyle Double; BorderColor (Hex "#c087f2") ] []
  ]
```

[[images/panel.png]]

Specification:

```fsharp
type BorderStyle =
  | Normal
  | Rounded
  | Thick
  | Double

type PanelProps =
  | BorderStyle of BorderStyle
  | BorderColor of Color
```       

```fsharp
val panel:
  props: PanelProps list ->
    subs: (View.Region -> View.ViewTree) list ->
    region: View.Region -> View.ViewTree
```

### Text

Prints text with different options.

Example:

```fsharp
let view = 
  text [ TextAlign Center; Color (Hex "#c0ffee") ] """
  🛸
   I WANT TO
   BELIEVE
  """
```

[[images/text.png]]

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

type Overflow =
  | Wrap
  | Clip
  | Ellipsis

type TextProps =
  | Color of Color
  | Background of Color
  | Attributes of Attribute list
  | Overflow of Overflow
  | TextAlign of Align
```

```fsharp
val text:
  props: TextProps list ->
    content: string -> region: View.Region -> View.ViewTree
```

### List

List element is useful for creating simple menu views.

Example:

```fsharp
let selected = 1
let view = 
  list [
    "📁 Home/"
    "📁 distribs/"
    "📁 repos/"
    "📁 scripts/"
    "📁 software/"
  ] selected
```

[[images/list.png]]

Specification:

```fsharp
val list:
  items: string list ->
    index: int -> region: View.Region -> View.ViewTree
```

### Table

Simple table made of columns, rows and text elements.

Example:

```fsharp
let model = 
  {| Headers = [ "PLAYER"; "AGE"; "RANK"; "COUNTRY" ]
     Columns = [ Fraction 1; Fraction 1; Fraction 1; Fraction 1 ]
     Data = [
       [ "Fan Zhendong";      "28"; "████████▊"; "CN" ]
       [ "Wang Chuqin";       "24"; "██████▊  "; "CN" ]
       [ "Harimoto Tomokazu"; "21"; "██████▋  "; "JP" ]
       [ "Calderano Hugo";    "29"; "█████▊   "; "BR" ] 
       [ "Ovtcharov Dmitry";  "37"; "████▌     "; "DE" ]  
     ] |}

let view =
  panel [] [
    table [ Columns model.Columns ] model.Headers model.Data
  ]
```

[[images/table.png]]

Specification:

```fsharp
type TableProps =
  | HeadersStyle of foreground: Color * background: Color
  | RowsStyle of foreground: Color * background: Color
  | Columns of LayoutProps list
  | BorderStyle of BorderStyle
  | BorderColor of Color
  | TextAlign of Align
  | CellStyle of row: int * column: int  * foreground: Color * background: Color
```

```fsharp
val table:
  props: TableProps list ->
    headers: string list ->
    data: string list list -> 
      region: View.Region -> View.ViewTree
```

### Raw

Raw element allows to redirect stdout from external sources (e.g. sixels graphic).

Example:

```fsharp
#r "nuget: SixPix"

open SixPix

let getSixels (filePath : string) (width, height) =
  use encoder = Sixel.CreateEncoder filePath
  let size = Sixel.GetCellSize()
  encoder.Resize(0, height * size.Height) |> ignore
  encoder.Encode()

let view = 
  raw getSixels @"path-to-image.jpg"
```

[[images/raw.png]]

Specification:

```fsharp
val raw:
  proc: ('model -> int * int -> string) ->
    model: 'model -> region: View.Region -> View.ViewTree
    when 'model: equality
```

### Rule

Rule is just a horizontal or vertical divider.

Example:

```fsharp
let view =
  rows [ Absolute 1; Absolute 1; Fraction 100 ] [
    text [ Color Yellow ] "Unacceptable!!"
    hr [ RuleColor Yellow ]
    raw getSixels @"path-to-image.jpg"
  ]
```

[[images/rule.png]]

Specification:

```fsharp
type RuleProps =
  | RuleStyle of BorderStyle
  | RuleColor of Color
```

```fsharp
val hr:
  props: RuleProps list ->
    region: View.Region -> View.ViewTree

val vr:
  props: RuleProps list ->
    region: View.Region -> View.ViewTree
```

### Empty

Useful for gaps in layout.

Example:

```fsharp
let view =
  columns [ Fraction 50; Fraction 50 ] [
    empty
    panel [] []
  ]
```

[[images/empty.png]]

```fsharp
val empty: View.Region -> View.ViewTree
```