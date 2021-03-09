# Basics
```yml
message: "Hello, world!"

# 'Hello, Jab!'
message_player: "Hello, %player%!"
```
- **message:** This is the most basic use of LangPack. This is a message without any need to format in order to use.
- **message_player:** This is a basic example of placeholders in LangPack. The **player** placeholder would be provided at the time of the call. 
> ###### NOTE: If **player** is not defined, the message would be "Hello, player!", using the variable's name instead as a fallback. If the **player** field is defined elsewhere (either in the same file or another), that definition is used.

# Groups
```yml
group:

  header: '[Group]'

  # Result: '[Group] This is a group message.'
  message: '%group.header% This is a group message.'
```
Groups are YAML sections that can store grouped entries and nest sub-groups. Groups can also import from other files with metadata definitions.

# Metadata
```yml
## SYNTAX
__metadata__:
  import: 'imported_file'
  # OR
  imports:
    - 'C:/events.yml'
    - 'commands'


## GROUP EXAMPLE
# File 'extra.yml'
header: '[Extra]'
# ...

  
# File 'example_en.yml'
group:

  __metadata__:
    import: 'extra'
  
  # Result: '[Extra] Hello, World!'
  message: '%group.header% Hello, World!'
# ...


# File 'example2_en.yml'
group:

  __metadata__:
    import: 'extra'

  # Import fields are shadowed when defined in the group.
  header: '[Example]'
  
  # Result: '[Example] Hello, World!'
  message: '%group.header% Hello, World!'
```
The metadata section allows for users of the library to manage how files load. Users can organize the contents of lang-packs to their preference. Imports are allowed for any file or group.

Import declaration variants are mutually exclusive. Only one can be used in a metadata definition.
- **import**: import only imports a single file as a string.
- **imports**: imports can import multiple files as a list.
> ###### NOTE: 
> ###### - Import definitions are below the priority of the group or file that imports. If an identical definition exists, the definition in the import is shadowed.
> ###### - Import definitions for groups will concatinate the query for the group and the imported definitions. E.G: ``group.imported_def``