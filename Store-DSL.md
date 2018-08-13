To set Krate up, you need to build a [[Store]]. This is done using the store DSL and it looks like this:

```kotlin
val store = buildStore<State, Command, Result> {

    commands {
        //...
    }

    results {
        //...
    }

    states {
        //...
    }
}
```

The initial line contains type arguments that should match your defined types.
The other blocks can be applied in any order and multiple blocks of the same type can be added.

## Commands
The primary purpose of the `commands` block is to define [[transformers]].
There are a number of convenience functions to do so, as well as [[interceptors]] and watchers.
These are all function that can be called in the block:

```kotlin
commands {
    transform<SubCommand> { commands ->
        // return Flowable<Result>
    }
    transformAll { commands ->
        // return Flowable<Result>
    }
    transformWithState<SubCommand> { commands, state ->
        // return Flowable<Result>
    }
    transformAllWithState { commands, state ->
        // return Flowable<Result>
    }
    intercept { commands ->
        // return Flowable<Command>
    }
    watch<SubCommand> { command ->
        // return nothing
    }
    watchAll { command ->
        // return nothing
    }
}
```

At least one transformer is required for the store to function.

## Results
The `results` block primarily for defining [[reducers]].
Just like for [[commands]], there are a number of convenience functions available to do so.
These are all function that can be called in the block:

```kotlin
results {
    reduce<SubResult> { state, result ->
        // return State
    }
    reduceAll { state, result ->
        // return State
    }
    intercept { results ->
        // return Flowable<Result>
    }
    watch<SubResult> { result ->
        // return nothing
    }
    watchAll { result ->
        // return nothing
    }
}
```

At least one reducer is required for the store to function.

## States
The `states` block handles everything regarding the [[state]],
most importantly setting the initial state of the [[store]].
Here are all function that can be called in the block:

```kotlin
states {
    initial = // initial state
    observeScheduler = // optional scheduler that states will be observed on
    intercept { states ->
        // return Flowable<State>
    }
    watchAll { state ->
        // return nothing
    }
}
```

The initial state must be set for the store to function.
