# Complex Definitions
```yml
flip_coin_message: "%player% flipped a coin! It landed %flip_coin%"

flip_coin:
    type: pool
    mode: random
    pool:
        - 'heads'
        - 'tails'
```
## Introduction
Complex definitions allow for more complex dialog components to process text that require more than placeholders. Complex definitions are defined as YAML sections with a ``type`` field.
> **NOTE:** If you do not define a ``type`` field, the complex definition will load as a group.

<br/>

## Pool
Pool is provided by default in all langpack distributions. The pool allows for a pool of text to be defined and polled when resolved to one of the items in the pool. The default mode is ``random``. 

The ``mode`` field defined how the pool polls the next item. The default mode is **random**. The modes for are: 
- **random** - Pick any item from the pool at random when polled.
- **sequential** - Pick the next item from the pool going top-to-bottom when polled.
- **sequential_reversed** - Pick the previous item from the pool going bottom-to-top when polled.

<br/>

## Action
> **NOTE:** Action is provided for the BungeeCord and Spigot distributions only.

```yml
# test -> The name of the test.
click_to_run:
type: action
text: '&a[Run]'
hover: 'Click to run this test'
command: '/lang test %test% run'

# test -> The name of the test.
# description -> The description of the test.
description:
- '&7---------------------&6%header.text%&7---------------------'
- '&7 Test: &6%test%'
- ''
- '&7 Description:'
- '&f    %description%'
- ''
- ' %click_to_run%'
- '&7---------------------------------------------------'
```

Action allows for packs to take advantage of MD5's TextComponent API in BungeeCord and Spigot. Action support hover messages and command-click support for text. This allows for dynamic implementations of TextComponents that are typically hard-coded in plugins, which can get messy. Having this option in LangPack keeps dialog clean and manageable.

<br/>

## API
```kt
interface Complex<E> {
    fun walk(definition: LangDefinition<*>): Complex<E>
    fun process(pack: LangPack, lang: Language, context: LangGroup?, vararg args: LangArg): E
    fun needsWalk(formatter: FieldFormatter): Boolean
    fun get(): E

    interface Loader<E : Complex<*>> {
        fun load(cfg: ConfigSection): E
    }
}
```

In order to make a custom complex definition, you must first implement the ``Complex`` interface. Definitions need to walk when a pack is loaded to perform post-load operations. ``process()`` allows complex definitions to process elements according to its needs through this method. ``needsWalk()`` allows the complex definition to tell the pack whether or not it needs to walk before invoking ``walk()``. ``get()`` returns the unprocessed result.

After implementing a complex definition, a ``Complex.Loader`` is required to tell the pack to load this instead of as a group. Simply assign this listener using ``LangPack.setLoader()`` prior to loading the pack.

> **NOTE: ** You can override loaders to replace complex implementations already provided.


##### Example: [StringPool.kt](https://github.com/asledgehammer/LangPack/blob/master/core/src/main/kotlin/jab/sledgehammer/langpack/core/objects/complex/StringPool.kt)