## Elements

#### Panel

Panel is like a region with a border.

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

#### Text

Prints text with different options.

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

#### List

List element is useful for creating simple menu views.

Specification:

```fsharp
val list:
  items: string list ->
    index: int -> region: View.Region -> View.ViewTree
```

#### Table

Simple table made of columns, rows and text elements.

Specification:

```fsharp
type TableProps =
  | HeadersStyle of foreground: Color * background: Color
  | RowsStyle of foreground: Color * background: Color
  | Columns of LayoutProps list
```

```fsharp
val table:
  props: TableProps list ->
    headers: string list ->
    data: string list list -> 
      region: View.Region -> View.ViewTree
```

#### Raw

Raw element allows to redirect stdout from external sources (e.g. sixels graphic).

Specification:

```fsharp
val raw:
  proc: ('model -> int * int -> string) ->
    model: 'model -> region: View.Region -> View.ViewTree
    when 'model: equality
```

#### Rule

Rule is just a horizontal or vertical divider.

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

#### Empty

Useful for gaps in layout.

```fsharp
val empty: View.Region -> View.ViewTree
```