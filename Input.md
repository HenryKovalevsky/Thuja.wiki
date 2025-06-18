## Input processing

Keyboard input processing is available.
Define key bindings to map input to messages.

```fsharp
type KeyInput =
  | Char of char
  | FKey of int
  | Up
  | Down
  | Left
  | Right
  | Enter
  | Backspace
  | Delete
  | Tab
  | BackTab

[<Flags>]
type KeyModifiers =
  | Shift = 1
  | Ctrl = 2
  | Alt = 4
```

```fsharp
val keyBindings: KeyInput * KeyModifiers -> Cmd<'msg>
```

Example:

```fsharp
// model
...

type Msg =
  | Previous
  | Next

// view
...

// update
...

// input
let keyBindings = function
  | Char 'q', _
  | Char 'c', KeyModifiers.Ctrl -> Program.exit()

  | Up, _ | Char 'k', _ -> Cmd.ofMsg Previous
  | Down, _ | Char 'j', _ -> Cmd.ofMsg MenuMsg Menu.Next
  
  | _ ->  Cmd.none

// program
Program.make model view update
|> Program.withKeyBindings keyBindings
|> Program.withTutuBackend
|> Program.run
```