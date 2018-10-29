The reducer maintains the state of the app by accepting [[results]] and turning them into new [[state]]s.

The reducer is defined in the `results` block in the [[Store DSL]]. `reduce` takes a lambda that has two parameters, the previous state, and a result. It will run sequentially and convert each result one to a new state.

## Examples
Here is an example of a reducer for a twitter-like application:

### Adding loaded tweets to a list
```kotlin
results {
    // ...
    reduce { state, result ->
        when (result) {
            Result.LoadingTweets -> {
                state.copy(isLoadingTweets = true)
            }
            Result.LoadedTweets -> {
                val allTweets = state.tweets + result.tweets
                state.copy(tweets = allTweets, isLoadingTweets = false)
            }
            // Exhaustively handle all results
        }
    }
}
```