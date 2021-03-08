# Metadata

```yml
__metadata__:
  import: "imported_file"
  # OR
  imports:
    - "C:/events.yml"
    - "commands"
```
The metadata section allows for users of the library to manage how files load. Users can organize the contents of lang-packs to their preference. This allows for injection into any file (or section!), from other files.

Import declaration variants are mutually exclusive. Only one can be used in a metadata definition.
- **import**: import only imports a single file as a string.
- **imports**: imports can import multiple files as a list.

# Basic Definitions
```yml
message: "Hello, world!"
message_player: "Hello, %player%!"
```
- **message:** This is the most basic use of LangPack. This is a message without any need to format in order to use.
- **message_player:** This is a basic example of placeholders in LangPack. The **player** placeholder would be provided at the time of the call. 
> ###### NOTE: If **player** is not defined, the message would be "Hello, player!", using the variable's name instead as a fallback. If the **player** field is defined elsewhere (either in the same file or another), that definition is used.

