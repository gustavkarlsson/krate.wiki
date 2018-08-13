Transformers are functions that handle your apps processes by turning [[commands]] into [[results]].
Each command can yield any number of [[results]] depending on the use case.

Transformers are defined in the `commands` block in the [[Store DSL]] and are typically implemented as lambdas that take `Flowable<Command>` as its argument and returns a `Flowable<Result>`.

There are a few functions available for defining transformers: `transformAll` will get all [[commands]] and leaves it up to the implementer to sort out which type of command it is, while `transform` takes a type argument and automatically filters and casts [[commands]] to the specified type. There are also two "state aware" versions named `transformAllWithState` and `transformWithState` which come with a second argument `getState` which can be invoked to access the current state of the store at any time.

## Examples
Here are some examples of different use cases and what their transformers could look like.

### Enable a setting
The first example demonstrates how a setting can be enabled from a command.
```kotlin
commands {
    // ...
    transform<Command.EnableNotifications> { commands ->
        commands.map {
            Result.SettingChanged("notifications", true)
        }
    }
}
```
We use `transform` to select only one type of commands and map the stream of commands to the intended results. Each command immediately yields exactly one result and the result is always the same.

### Toggle a setting
This example is similar to the last one but toggles the current state instead of setting it to a specified value.
```kotlin
commands {
    // ...
    transformWithState<Command.ToggleNotifications> { commands, getState ->
        commands.map {
            val oldValue = getState().settings["notifications"]
            Result.SettingChanged("notifications", !oldValue)
        }
    }
}
```
We get the current state to determine its setting and invert the value in the result.

### Post a tweet
In this example, we will make an asynchronous call (using an Rx Single) which can result in either a success or a failure.
```kotlin
commands {
    // ...
    transform<Command.PostTweet> { commands ->
        commands.flatMapSingle { command ->
            twitterApi.postTweet(command.text)
                .map {
                    Result.TweetPosted
                }
                .onErrorReturn { throwable ->
                    Result.TweetError(throwable.message)
                }
                .startWith(Result.PostingTweet)
        }
    }
}
```
The use of `flatMapSingle` allows us to work with the made up RxJava-based `twitterApi` and if the call fails, we pass a `Result.TweetError` instead of a `Result.TweetPosted`. We also send off an `Result.PostingTweet` result before each request. This result will modify the state to indicate that a tweet is being posted, and the GUI can react by showing a progress indicator.
