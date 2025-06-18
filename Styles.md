## Styles

Note: Style support depends on your terminal and operating system. Some styles may render inconsistently or be unavailable.

```fsharp
module Color = 
  // default
  val Reset: Color = Color.Reset

  // standard ansi set
  val Black: Color
  val DarkGrey: Color
  val Red: Color
  val DarkRed: Color
  val Green: Color
  val DarkGreen: Color
  val Yellow: Color
  val DarkYellow: Color
  val Blue: Color
  val DarkBlue: Color
  val Magenta: Color
  val DarkMagenta: Color
  val Cyan: Color
  val DarkCyan: Color
  val White: Color
  val Grey: Color

  // additional colors
  val Rgb: r: byte -> g: byte -> b: byte -> Color
  val Hex: hex: string -> Color
```

```fsharp
// https://en.wikipedia.org/wiki/ANSI_escape_code#SGR_parameters
module Attribute =
  val Reset: Attribute
  val Bold: Attribute
  val Dim: Attribute
  val Italic: Attribute
  val Underlined: Attribute
  val SlowBlink: Attribute
  val RapidBlink: Attribute
  val Invert: Attribute
  val Conceal: Attribute
  val Strike: Attribute
  val SGR: param: string -> Attribute
```