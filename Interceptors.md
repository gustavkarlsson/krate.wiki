Interceptors are functions that change the store in very powerful ways by intercepting either **commands**,
**results** or **states**. They take a `Flowable<T>` and must return the same.
Interceptors run in the order they are added.

The Krate DSL contains convenience functions for creating a special type of interceptors called a *watcher*.
Watchers are functions that can read elements from the stream without modifying it.
Typical use cases include logging and analytics.

## Examples
Here are a few examples of interceptors.

### Prevent identical subsequent states
```kotlin
states {
    // ...
    intercept { states ->
        states.distinctUntilChanged()
    }
}
```

### Log all state changes
```kotlin
states {
    // ...
    watchAll { state ->
        logger.debug(state)
    }
}
```

### Record every successful tweet
```kotlin
results {
    // ...
    watch<Result.PostedTweet> {
        analytics.record("posted_tweet")
    }
}
```