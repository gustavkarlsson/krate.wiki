A result is an object that represents the outcome of a command
and contains just enough data necessary to modify the state to represent this.

Commands can produce multiple different results and each one should be modeled as its own class.
However, they must all inherit from a single parent class.
It can therefore be a good idea to make this parent class a sealed class.

The concrete result classes should be simple data classes and should not contain any functions.

## Examples

Here are some examples of results in a made up twitter app:

```kotlin
sealed class Result

data class LoggedIn(val user: User) : Result()

object LoggedOut : Result()

object SavedDraft : Result()

object DiscardedDraft : Result()

object Posting : Result()

data class Posted(val tweet: Tweet) : Result()

data class PostingFailed(val message: String) : Result()

object LoadingMore : Result()

data class LoadedMore(val tweets: List<Tweet>) : Result()

data class LoadingMoreFailed(val message: String) : Result()

```

If you compare these results to the examples in [[Commands]] you can see that they are related.
For example: A `Post` can first result in `Posting` followed by either `Posted` or `PostingFailed`.
That way, the state can update progress indicators and display success or error notifications
to track the progress.
