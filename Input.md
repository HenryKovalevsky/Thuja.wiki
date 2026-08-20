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
  | Escape 
  | Spacebar

[<Flags>]
type KeyModifiers =
  | None = 0b000 
  | Alt = 0b001 
  | Shift = 0b010 
  | Ctrl = 0b100  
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
|> Program.run
```