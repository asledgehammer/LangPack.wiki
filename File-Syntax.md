
```yml
__metadata__:

  # import only imports a single file as a string.
  import: "imported_file"

  # imports can import multiple files as a list.
  imports:
    - "C:/events.yml"
    - "commands"

field: "This is a message."

example_section:
  header: "[Info]"
  header_field: "%example_section.header% %field%"
  # %player% -> The name of the player.
  args_field: "%example_section.header% This is a message for %player%."

```