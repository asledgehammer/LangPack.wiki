# Project

## Files
LangPack uses [YAML](https://en.wikipedia.org/wiki/YAML) files, using the extension **.yml**. The syntax for filenames are ``{pack_id}_{locale}.yml``. 

<br/>

## Directory
All files need to be in the same directory that is loaded.
LangPack has the option to save yml files in the default directory named ``lang``, which sits at the root folder of the program when executed. You have the option to pass flags to save yml files via ``LangPack.append("id", save=false, overwrite=false)``. These files will save and load from this directory. You also have the option to store your files in another location, passing that directory to the constructure for LangPacks. Consider using the global lang folder for lang packs to make it easier to define and manage one or more packs for end-users.

> **NOTE:** Any files imported can be outside of the directory using ``__metadata__``. Consider using folders inside of the directory to make it easier for modifications to occur.

<br/>