# Metadata

```yml
__metadata__:
  import: "imported_file"
  # OR
  imports:
    - "C:/events.yml"
    - "commands"
```
## Summary
The metadata section allows for users of the library to manage how files load. Users can organize the contents of lang-packs to their preference. This allows for injection into any file (or section!), from other files.

## Fields
import declaration variants are mutually exclusive. Only one can be used in a metadata definition.
- **import**: import only imports a single file as a string.
- **imports**: imports can import multiple files as a list.
