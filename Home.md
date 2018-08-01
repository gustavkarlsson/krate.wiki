Krate consists of a few components, all working together in a cycle:

[[/images/component-flow.png|Component flow]]

### States

A state is an immutable object that represents your application state. The contents are not limited
to application data, but can also include things such as ongoing network requests or unprocessed error messages.

### Commands

A command represents something the app should do, such as posting a tweet or toggling a setting.
It typically originates from some user action such as typed text or a button press.

### Results

A result is the outcome of a command. When a command is executed it can generate any number of results.
A typical result would be the success or failure of some command, but it could also indicate progress
of a long-running command.

### Transformers

A transformer is a function that executes commands and turns them into results.
For example: A transformer in a twitter client might take `PostTweet` commands, turn them into API calls,
and then return the outcome as a `PostedTweet` or `TweetError` result.

More about [[Transformers]]

### Reducers

A reducer is a function that takes the current state and some result, and generates a new state from that.
Reducers run sequentially to guarantee that the state is updated in a predictable manner.

More about [[Reducers]]

### Watchers

Watchers are side-effects that don't impact the state of the application.
They are perfect for logging and analytics.

More about [[Watchers]]

### Store

The store is where everything comes together. The store takes commands as input and outputs
an observable stream of states. It's created with an initial state and a set of transformers and reducers.
It then takes care of routing incoming commands to transformers, results to reducers,
and state updates to its subscribers.
