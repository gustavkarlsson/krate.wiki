The state of your app should be modeled in an immutable class.
This class should include everything needed to render the app, such as:
* Domain data
* Progress of asynchronous tasks
* Unprocessed events (errors, notifications, etc)
* Current visible screen

It's a good idea to design the state as a Kotlin data class with defaults for all fields.

## Examples

Here is an example state class for a made up twitter app:

```kotlin
data class State(
    val user: User? = null,
    val draft: String? = null,
    val tweets: List<Tweet> = emptyList(),
    val isTweeting: Boolean = false,
    val isLoadingMoreTweets: Boolean = false,
    val notifications: List<String> = emptyList(),
    val errors: List<Throwable> = emptyList()
)
```
