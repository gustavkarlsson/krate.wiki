Transformers turn commands into results. A single command can yield any number of results depending on the use case.

There are two ways to create a transformer, the first one (`transform`) will accept all commands and leaves it up to the implementer to figure out the actual command. The other one (`transformByType`) takes a type argument and will automatically filter and cast commands to the specified type.

The transformer has a receiver type of `Observable<Command>` and takes as a second argument a function to access the current state (`() -> State`). Accessing the state is of course optional.

## Examples

### Enable a setting
This is a very simple example where we just want to change the state immediately.
We use `transformByType` to select only one type of commands and map the stream of commands (`this`) to the intended results.
```kotlin
transformByType<Command.EnableNotifications> {
    this.map {
        Result.SettingChanged("notifications", true)
    }
}
```

### Toggle a setting
This example is similar to the previous, but we use the current state to determine the result.
The current state is always available by invoking the function argument of the lambda.
```kotlin
transformByType<Command.ToggleNotifications> { getState ->
    this.map {
        val oldValue = getState().settings["notifications"]
        Result.SettingChanged("notifications", !oldValue)
    }
}
```