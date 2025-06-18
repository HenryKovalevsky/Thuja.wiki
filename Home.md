# Welcome to Thuja Wiki!

**Thuja** is designed with an eye on ["model view update"](https://guide.elm-lang.org/architecture/) style of architecture. 


## Basic concepts 

**Model** represents the application's state, defined as an immutable data structure.

**View** is a function that takes the model as input and produces a visual representation of the user interface, composed of _view elements_.

**Update** is a function that takes a _message_ and the current model as input, and produces a new model and, optionally, new _commands_ to process.

The user interface is typically updated as follows:

- The user interacts with the view, triggering a message;
- The update function receives the message and the current model;
- The update function calculates a new model based on the message and the current model;
- The view function takes the new model and renders the updated UI.