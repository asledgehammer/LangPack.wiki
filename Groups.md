# Groups

```yml
group:
  header: '[Group]'

  # Result: '[Group] This is a group message.'
  message: '%header% This is a group message.'
```
```yml
proxy_message: '%group.message%'
```
## Basics
Groups containin definitions and sub-groups. They work as YAML sections.

> **NOTE:** Calling a definition outside of the group requires the group ID.  Placeholders that reference other items in the same group can call to it directly without the group ID.


<br/>

## Language Support
Resolving definitions in groups works the same across multiple language files. If the pack is queried for ``group.message`` in *Japanese* and the group.message is found in the fallback language *English*, if ``group.header`` exists in a *Japanese* language file, that definition is resolved and used for the *English* ``group.message``. This ensures that when resolving with a language specified that the message is in as much of the language as defined.
