Reducers maintain the state of the app by monitoring responses and turning them into new states. Since reducers always run in a predictable sequence, application [[state]] can always be kept "under control".

Reducers are defined in the `results` block in the [[Store DSL]] and can be added using two functions: `reduceAll` will get all [[results]] and leaves it up to the implementer to figure out what to do with them, while `reduce` takes a type parameter that automatically filters and casts [[results]] to the specified type.

The recommended approach is using `reduce`, as this keeps the reducers small and testable. However, for small apps, a single reducer can use a `when` block to ensure that all possible [[results]] are considered (they must be defined as sealed classes for this to work). The obvious drawback is of course that this single function gets a lot of responsibility and becomes increasingly difficult to maintain and test.

## Examples
Here are some examples of different use cases and what their reducers could look like.

### Adding loaded tweets to a list
```kotlin
results {
    // ...
    reduce<Result.LoadedTweets> { state, result ->
        val allTweets = state.tweets + result.tweets
        state.copy(tweets = allTweets)
    }
}
```
Since `state` is a data class, we can use `copy` to easily create a new [[state]] with all properties intact except for the one we want to change.

### Logging out a user
```kotlin
results {
    // ...
    reduce<Result.LoggedOut> { state, _ ->
        state.copy(user = null)
    }
}
```
The result doesn't contain any data. The type itself tells us all we need to know.

### Updating the users email address
```kotlin
results {
    // ...
    reduce<Result.EmailChanged> { state, result ->
        val currentUser = requireNotNull(state.user) { "Cannot update email of a null user" }
        val newUser = currentUser.copy(email = result.email)
        state.copy(user = newUser)
    }
}
```
Here, we go one level deeper to "change" the user. Since the user property can technically be null, an exception can be thrown. A "safer" alternative to this approach would be to ignore null users and just return the old [[state]] in those situations (just don't forget to log the error!).
