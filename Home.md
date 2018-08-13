Krate is a reactive state management library for Kotlin and RxJava.
The goal of the project is to help developers to build reactive applications using best practices.

It does this by setting up a cyclic data flow where [[commands]] are sent in on one end,
and a continuous stream of of [[state]] updates can be observed on the other end.

[[/images/component-flow.png|Component flow]]

## Components

Krate consists of a few of different components working together:

### [[State]]

A state is an immutable object that represents your application state at some point in time.
Because the state is immutable, "changes" come in the form of new state objects.

### [[Commands]]

A command is an object that represents something the app should do,
such as posting a tweet or toggling a setting.
It typically originates from some user action such as typed text or a button press.

### [[Results]]

A result is an object that represents the outcome of a command.
When a command is executed it can generate any number of results.
Multiple results can be used to indicate progress of a long-running command.

### [[Transformers]]

A transformer is a function that takes commands and turns them into results.
For example: A transformer in a twitter client might take `PostTweet` commands, turn them into API calls,
and then return the outcome as a `PostedTweet` or `TweetError` result.

### [[Reducers]]

A reducer is a function that takes the current state and some result, and generates a new state from that.
Reducers run sequentially to guarantee that the state is updated in a predictable manner.

### [[Interceptors]]

Interceptors can be used to change the behavior of the store at different points.

### [[Store]]

The store is where everything comes together. The store takes commands as input
and outputs an observable stream of states.
It's created using the [[Store DSL]] with an initial state and a set of transformers and reducers.
It then takes care of routing incoming commands to transformers, results to reducers,
and state updates to its subscribers.
