Let's create a very simple application with a counter.
The counter starts at 100 and using buttons we can count it down towards 0.
At any time it can also be reset back to 100.

**State**

The state is a simple data class with a count property. Note that it is immutable.
```kotlin
data class State(val count: Int)
```

**Commands**

For the commands, we define a single parent class and two subclasses,
one for resetting the counter and one for counting down.
```kotlin
sealed class Command {
    object Reset : Command()
    data class CountDown(val amount: Int) : Command()
}
```

**Results**

The results are created similarly to the commands and contain all the information necessary to create a new state state.
One sets the count to a specific value, and the other adjusts it by some amount.
```kotlin
sealed class Result {
    data class NewCount(val newCount: Int) : Result()
    data class AdjustCount(val amount: Int) : Result()
}
```

**Store**

To create the store, we use a builder function and give it our state, command, and result classes as type parameters:
```kotlin
val store = buildStore<State, Command, Result> {
    
    setInitialState(State(100))
    
    // Transformers
    
    // Reducers
}
```
We also initialize the state with the counter set to 100.

**Transformers**

We will need two transformers. The first one handles resets:

```kotlin
transformByType<Command.Reset> {
    map { Result.NewCount(100) }
}
```

The transformer is a lambda with a receiver type of `Observable<Command.Reset>`.
The body transforms the commands into results using the RxJava `map` operator.
In this case, every command generates exactly one result, but using operators such as `flatMap` we could asynchronously
generate any number of results.

The second transformer is a bit more complex and uses data from each command to generate results:
```kotlin
transformByType<Command.CountDown> {
    map { it.amount }
        .filter { it > 0 }
        .map { Result.AdjustCount(-it) }
}
```

Here we also see a filter preventing the countdown from going up by ignoring non-positive commands.

**Reducers**

Our first reducer is very simple and sets the counter to whatever the result contains:

```kotlin
reduceByType<Result.NewCount> { _, result ->
    State(result.newCount)
}
```

The first parameter (state) is ignored here because we don't care about the previous state when setting a new count.

For our second reducer, we will use the existing state to generate the new state
(with a safeguard to avoid negative numbers):

```kotlin
reduceByType<Result.AdjustCount> { state, result ->
    val newCount = max(state.count + result.adjustment, 0)
    State(newCount)
}
```

**Using the store**

Now that we've built the store, we can start using it!
```kotlin
// Subscribe to state updates and render the view
store.states.subscribe { state ->
    render(state)
}

// Bind events to commands
countDownALittleButton.setOnClickListener {
    store.issue(Command.CountDown(1))
}
countDownALotButton.setOnClickListener {
    store.issue(Command.CountDown(10))
}
resetButton.setOnClickListener {
    store.issue(Command.Reset)
}
```

After starting the store, we can add as many subscribers as we wish. They will initially get the current state,
and then all state updates that follow.