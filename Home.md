Krate consists of a few components:

### State

The state is an immutable object that represents your application state. The contents are not limited
to application data, but can also include things such as ongoing network requests or unprocessed error messages. A good idea is to use a Kotlin data class for modeling the state.

### Commands

A command is an object that represents something the app should do, such as posting a tweet, refreshing
a list, or toggling a setting. It typically originates from some user action such as typed text or a button press. All commands must inherit from a common base class and should contain contextual details necessary to execute it. Kotlin sealed classes are great for modeling commands.

### Results

A result is an object that represents the outcome of a command. When a command is executed, it can generate any number of results. A typical result would be the success or failure of some command, but it could also indicate progress of a long-running command. For example, a network request command could first generate an `InFlight` 
later followed by a `Success` or `Error` result. All results must inherit from a common base class and should contain the data necessary to update the state.

### Transformers

A transformer is a function that takes a stream of commands (of a given type) and returns a stream of results.
Transformers handle the business logic of the application, making sure that each command is processed and generates correct results.

Transformers also have access to the current state. This can be useful for preventing multiple overlapping network requests or figuring out out what data to load next.

More about [[Transformers]]

### Reducers

A reducer is a function that takes 2 arguments: The current state and a result of some given type, and generates a new state from that. All reducers run sequentially to guarantee that the state is updated in a predictable manner.

More about [[Reducers]]

### Store

This is where everything comes together. The store takes commands as input and outputs a stream of state updates. It's created with an initial state and a set of transformers and reducers. It then takes care of routing incoming commands to transformers, results to reducers, and state updates to its subscribers.

### Watchers

Watchers are side-effects that don't impact the state of the application. Perfect for logging and analytics.

More about [[Watchers]]

[[/images/component-flow.png|Component flow]]
