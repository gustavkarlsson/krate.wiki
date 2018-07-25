Krate consists of a few components:

### State

The state is an immutable class that represents your application state at any given time. The contents are not limited
to application data, but can also include things such as ongoing network requests or unprocessed error messages.  
A good idea is to use a kotlin data class to model the state.

### Commands

A command is a class that represents the intention to do something in your app, such as posting a tweet, refreshing
a view, or toggling a setting. It typically originates from some user action such as typed text or a button press.
All commands must inherit from a common superclass and should contain the data necessary to execute it.

### Results

A result is a class that represents the result of a command. When a command is executed, it can generate any number of
results. A typical result would be the success or failure of some command, but it could also indicate progress of a
long-running command. For example, a network request command could first generate an `InFlight` 
later followed by a `Success` or `Error` result. All results must inherit from a common superclass and should contain
the data necessary to update the state.

### Transformers

A transformer is a function that takes a stream of commands (of a given type) and returns a stream of results.
Transformers handle the business logic of the application, making sure that each command is processed and generates
the appropriate results.

### Reducers

A reducer is a function that takes 2 arguments: The current state and a result of some given type, and generates a new
state from that. All reducers run sequentially to guarantee that the state is updated in a predictable manner.

### Store

This is where everything comes together. The store takes commands as input and outputs a stream of state updates.
It's created with an initial state and a set of transformers and reducers. It then takes care of routing incoming
commands to transformers, results to reducers, and state updates to its subscribers.
