## Basic concepts 

**Model** represents the application's state, defined as an immutable data structure.

**View** is a function that takes the model as input and produces a visual representation of the user interface, composed of _view elements_.

**Update** is a function that takes a _message_ and the current model as input, and produces a new model and, optionally, new _commands_ to process.

The user interface is typically updated as follows:

- The user interacts with the view, triggering a message;
- The update function receives the message and the current model;
- The update function calculates a new model based on the message and the current model;
- The view function takes the new model and renders the updated UI.

## Example

Simple example with
- an integer counter as a _model_,
- text element as a _view_,
- keyboard input handler as an _update_.

```fsharp
// model
let counter = 0

// view
let view counter =
  text [ TextAlign Center ] $"Counter: {counter}"

// update
let update counter event  =
  match event with
  | Char 'c', KeyModifiers.Ctrl -> counter, Program.exit()
  | Up, _ -> counter + 1, Cmd.none
  | Down, _ -> counter - 1, Cmd.none
  | _ -> counter, Cmd.none
```

Than we build and run program:

```fsharp
// program
Program.make counter view update
|> Program.withKeyBindings Cmd.ofMsg // use keyboard input as messages
|> Program.withTutuBackend // cross-term backend implementation
|> Program.run
```

[[images/example.gif]]