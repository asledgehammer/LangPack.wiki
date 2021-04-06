## Project Structure

<br/>

### plugin.yml
```yml
# plugin.yml
depends [LangPack]
```

### Java
```java
SpigotLangPack pack;

/* Load the default directory and save files not present. */
pack = new SpigotLangPack(getClassLoader());
pack.append("mypack", true, false);

/* Load a directory from your own lang folder. */
File langDir = new File(getDataFolder(), "lang");
// [Save Resources here]
pack = new SpigotLangPack(getClassLoader(), langDir);
pack.append("mypack");
```

### Kotlin

```kt
val pack: SpigotLangPack

/* Load the default directory and save files not present. */
pack = SpigotLangPack(classLoader)
pack!!.append("mypack", save = true, overwrite = false)

/* Load a directory from your own lang folder. */
val langDir = File(dataFolder, "lang")
// [Save Resources here]
pack = SpigotLangPack(classLoader, langDir)
pack!!.append("mypack")
```

## [SpigotLangPack](https://github.com/asledgehammer/LangPack/blob/master/minecraft/spigot/src/main/kotlin/jab/sledgehammer/langpack/spigot/SpigotLangPack.kt) API

```kt
/**
 * Broadcasts a message to all online players, checking their locales and sending the corresponding dialog.
 *
 * @param query The ID of the dialog to send.
 * @param args The variables to apply to the dialog sent.
 */
fun broadcast(query: String, vararg args: LangArg)

/**
 * Messages a player with a given field and arguments. The language will be based on [Player.getLocale].
 *   If the language is not supported, [LangPack.defaultLang] will be used.
 *
 * @param player The player to send the message.
 * @param query The field to send.
 * @param args Additional arguments to apply.
 */
fun message(player: Player, query: String, vararg args: LangArg)

/**
 * @param player The player to read.
 *
 * @return Returns the language of the player's [Player.getLocale]. If the locale set is invalid, the fallBack
 *   is returned.
 */
fun getLanguage(player: Player): Language
```