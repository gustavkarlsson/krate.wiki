A command (sometimes called an intent) is an object that instructs your app what to do
and contains just enough data necessary to convey that information.

Apps can support multiple commands and each one should be modeled as its own class.
However, they must all inherit from a single parent class.
It can therefore be a good idea to make this parent class a sealed class.

The concrete command classes should be simple data classes and should not contain any functions.

## Examples

Here are some examples of commands in a made up twitter app:

```kotlin
sealed class Command

data class LogIn(val username: String, val password: String) : Command()

object LogOut : Command()

data class SaveDraft(val text: String) : Command()

object DiscardDraft : Command()

data class Post(val text: String) : Command()

data class Like(val tweet: Tweet) : Command()

data class Retweet(val tweet: Tweet) : Command()

data class Comment(val tweet: Tweet, val text: String) : Command()

data class LoadMore(val lastLoaded: Tweet) : Command()

```
