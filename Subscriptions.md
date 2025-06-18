## Subscriptions

Sometimes we have a source of events that runs independently of user interaction. We can use subscription to external source to forward its events to our update function.

Example:

```fsharp
// model
...

type Msg = 
  | Tick of DateTime

// view
...

// update
...

// subscriptions
let subscription dispatch =
  let timer = new Timer(Interval = 1000)

  timer.Elapsed.Add(fun _ -> dispatch <| Tick DateTime.Now)

  timer.Start()

// program
Program.make model view update
|> Program.withSubscriptions [subscription]
|> Program.withTutuBackend
|> Program.run

```