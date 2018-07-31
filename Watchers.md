Watchers are side effects that can read but not influence components of the store (**commands**, **results** and **states**). Typical use cases for watchers include logging and analytics.

## Examples
Here are a few examples of different types of watchers.

### Log all commands
```kotlin
watchCommands {
    logger.debug(it)
}
```

### Record every successful tweet
```kotlin
watchResultsByType<Result.PostedTweet> {
    analytics.log("posted_tweet")
}
```

### Record every state change (for debugging purposes)
```kotlin
watchState {
    recorder.write(it)
}
```