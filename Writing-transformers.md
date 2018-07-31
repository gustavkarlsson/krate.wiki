Transformers handle your apps business logic by turning commands into results. A single command can yield any number of results depending on the use case.

There are two functions available for creating transformers, `transform` will accept all commands and leaves it up to the implementer to figure out the actual command, while `transformByType` takes a type argument and automatically filters and casts commands to the specified type.

The lambda argument you provide has a receiver type of `Observable<Command>` (meaning "this" refers to the observable) and takes as a second argument a function to access the current state `() -> State`. The lambda must return an `Observable<Result>`.

## Examples
Here are some examples of different use cases and what their transformers could look like.

### Enable a setting
The first example demonstrates how a setting can be enabled from a command.
```kotlin
transformByType<Command.EnableNotifications> {
    this.map {
        Result.SettingChanged("notifications", true)
    }
}
```
We use `transformByType` to select only one type of commands and map the stream of commands to the intended results. Each command immediately yields exactly one result and the result is always the same.

### Toggle a setting
This example is similar to the last one but toggles the current state instead of setting it to a specified value.
```kotlin
transformByType<Command.ToggleNotifications> { getState ->
    this.map {
        val oldValue = getState().settings["notifications"]
        Result.SettingChanged("notifications", !oldValue)
    }
}
```
We get the current state to determine its setting and invert the value in the result.

### Post a tweet
In this example, we will make an asynchronous call (using an Rx Single) which can result in either a success or a failure.
```kotlin
transformByType<Command.PostTweet> {
    this.flatMapSingle { command ->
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
```
The use of `flatMapSingle` allows us to work with the made up Rx-based  `twitterApi` and if the call fails, we pass a `Result.TweetError` instead of a `Result.TweetPosted`. We also send off an `Result.PostingTweet` result before each request. This result will modify the state to indicate that a tweet is being posted, and the GUI can react by showing a progress indicator.
