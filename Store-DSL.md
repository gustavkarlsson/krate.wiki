To set Krate up, you need to build a **Store**. This is done using the Store DSL and it looks like this:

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

## commands
The primary purpose of the commands block is to define transformers.
There are a number of convenience functions to do so, as well as interceptors and watchers.
Here are all function that can be called in the block:

```kotlin
commands {
    transform<SubCommand> { commands ->
        //...
    }
    transformAll { commands ->
        //...
    }
    transformWithState<SubCommand> { commands, state ->
        //...
    }
    transformAllWithState { commands, state ->
        //...
    }
    intercept { commands ->
        //...
    }
    watch<SubCommand> { command ->
        //...
    }
    watchAll { command ->
        //...
    }
}
```

At least one transformer is required for the store to function.

## results
The primary purpose of the results block is to define reducers.
Just like for commands, there are a number of convenience functions available.
Here are all function that can be called in the block:

```kotlin
results {
    reduce<SubCommand> { state, result ->
        //...
    }
    reduceAll { state, result ->
        //...
    }
    intercept { commands ->
        //...
    }
    watch<SubCommand> { command ->
        //...
    }
    watchAll { command ->
        //...
    }
}
```

At least one reducer is required for the store to function.

## states
The states block handles everything regarding the state.
Most importantly setting the initial state of the store.
Here are all function that can be called in the block:

```kotlin
states {
    initial = // the initial state
    observeScheduler = // optional scheduler that states will be observed on
    intercept { commands ->
        //...
    }
    watchAll { command ->
        //...
    }
}
```

The initial state must be set for the store to function.
