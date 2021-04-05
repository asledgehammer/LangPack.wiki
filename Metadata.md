# Metadata
```yml
## Syntax
__metadata__:
  import: 'imported_file'
  # OR
  imports:
    - 'C:/events.yml'
    - 'commands'

```
```yml
# File 'extra.yml'
header: '[Extra]'
```
```yml
# File 'example_en.yml'
group:

  __metadata__:
    import: 'extra'
  
  # Result: '[Extra] Hello, World!'
  message: '%group.header% Hello, World!'
```
```yml
# File 'example2_en.yml'
group:

  __metadata__:
    import: 'extra'

  # Import fields are shadowed when defined in the group.
  header: '[Example]'
  
  # Result: '[Example] Hello, World!'
  message: '%group.header% Hello, World!'
```
Metadata is for manageing how files load. Authors can organize the contents of packs to their preference. Imports are allowed for files and groups.

Import declaration variants are mutually exclusive. Only one can be used in a metadata definition.
- ``import``: import only imports a single file as a string.
- ``imports``: imports can import multiple files as a list.
 
Import definitions are below the priority of the group or file that imports. If an identical definition exists, the definition in the import is shadowed. Import definitions for groups will concatinate the query for the group and the imported definitions. E.G: ``group.imported_definition``