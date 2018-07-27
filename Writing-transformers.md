Transformers handle your apps business logic by turning commands into results. A single command can yield any number of results depending on the use case.

There are two functions available for creating transformers, `transform` will accept all commands and leaves it up to the implementer to figure out the actual command, while `transformByType` takes a type argument and will automatically filter and cast commands to the specified type.

The lambda argument you provide has a receiver type of `Observable<Command>` ("this" will refer to the observable) and takes as a second argument a function to access the current state (`() -> State`). Accessing the state is of course optional but can sometimes come in handy.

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