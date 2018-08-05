Watchers are side effects that can read but not influence components of the store (**commands**, **results** and **states**). Typical use cases for watchers include logging and analytics.

Watchers can be added in any of the `commands`, `results`, `states` or `errors` blocks.

## Examples
Here are a few examples of different types of watchers.

### Log all commands
```kotlin
commands {
    // ...
    watchAll {
        logger.debug(it)
    }
}
```

### Record every successful tweet
```kotlin
results {
    // ...
    watch<Result.PostedTweet> {
        analytics.log("posted_tweet")
    }
}
```
