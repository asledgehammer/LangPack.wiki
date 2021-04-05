# Basic
```yml
message: "Hello, world!"
```
This is the most basic example. This is a message without any formatting.
<br/>
<br/>

# Placeholder
```yml
# player -> The name of the player to greet.
message_player: "Hello, %player%!"
```
- **message_player:** The **player** placeholder would be provided at the time of the call.
<br/>
<br/>

# Flags & Properties
```yml
# Example of a flag that resolves when the pack is loaded.
#
# world -> The world name to display in the message. 
message: "Welcome to %!world%."

# Example of a placeholder using custom fallback text.
#
# player -> The name of the player to greet.
# world -> The world name to display in the message.
message_player: "%player=An unknown player% has joined the %world%. Say hi!"
```

- **Resolve Flag:** The ``!`` flag tells the pack to resolve the flag immediately after loading a pack. This flag is useful for constant values for parameters. 
    > **WARNING:** Make sure that the placeholder is present after loading, otherwise the pack will resolve the placeholder as the fallback text.

- **Package-Scope flag:** The ``~`` flag tells the pack to begin looking for the flag at the package level. By default the lookup starts at the group of the definition looking for the value.
    > **NOTE:** Using ``~`` on a placeholder outside of a group is redundant. 

- **Fallback:** The ``=`` flag tells the pack that a value uses custom fallback text. Define the custom fallback text on the right-hand side of the symbol.
    > **Note:** The default fallback text is the variable's name.
