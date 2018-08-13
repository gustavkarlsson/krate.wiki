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
