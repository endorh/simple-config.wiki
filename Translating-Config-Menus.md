Minecraft is translated with JSON based translation maps. Simple Config automatically maps config entries to translation keys based on their path.
Additionally, Simple Config uses these translation keys to provide documentation comments within [[Config Files]].

This serves two purposes:
* It eliminates the need for mod developers to write entry descriptions in two different locations, one as a config file comment, and another as a translation for a menu. This way, entry descriptions do not need to be written within source code files.
* It enables the community to translate config menus/files of mods, even if the mod developers never planned to support their languages. It can also help mod developers that have the means to translate their mods do so better.

However, this approach has two main disadvantages:
* Entry descriptions can no longer be in the same location as their declaration. This can be a hindrance when restructuring/modifying your config file.
* The amount of translation keys can be pretty large, which may seem daunting.

Regarding this last problem, you should keep in mind that the possibility of defining all these translation keys is not an obligation.
Mod developers should not feel obliged to provide fancy titles/tooltips in their config menus.

***

* [**Automatic Translation Keys**](#automatic-translation-keys)
* [**Translated Enum Entries**](#translated-enum-entries)
* [**Bean/Data Class Entries**](#beandata-class-entries)
* [**Undefined Keys**](#undefined-keys)
* [**Documentation Comments**](#documentation-comments)
* [**Translation Debug Mode**](#translation-debug-mode)
* [**Examples**](#examples)

## Automatic Translation Keys
For each config entry, config group and config category, the following two translation keys are defined:
- `<modid>.config.<type>.<path>` for the title of the entry/group/category
- `<modid>.config.<type>.<path>:help` for the tooltip of the entry/group/category

where `<modid>` is the mod ID of the config file, `<type>` is the config type of the entry/group/category in lower case (`client`/`server`/`common`), and `<path>` is the dot-separated path to the entry/group/category, as you'd use to access the entry with commands.

Tooltip translation keys may use line breaks (`\n` in JSON strings) to provide multiline tooltips.
Long tooltip lines are also wrapped automatically (you don't need to use line breaks for that).

## Translated Enum Entries
Simple Config can also automatically map enum values used in enum entries to translation keys.
These keys depend only on the enum type, not on the entry they're used in, so you can reuse the same enum class in multiple entries.

The assigned translation keys for entry values are:
- `<modid>.config.enum.<EnumClassName>.<ENUM_VALUE_NAME>` for the enum values
- `<modid>.config.enum.<EnumClassName>.<ENUM_VALUE_NAME>:help` for the tooltip that shows when hovering the entry button, if this value is selected

## Bean/Data Class Entries
Similarly, Simple Config also maps entries from Bean/Data Class types to translation keys, under the `<modid>.config.bean` and `<modid>.config.data` respective namespaces.
As with enums, these keys depend only on the bean/data class type, not on the entry they're used in, so you only need to define them once.

The assigned translation keys for bean properties are:
- `<modid>.config.bean.<BeanClassName>.<property_name>` for the title of the property
- `<modid>.config.bean.<BeanClassName>.<property_name>:help` for the tooltip of the property

Likewise, the assigned translation keys for data class properties are:
- `<modid>.config.data.<DataClassName>.<property_name>` for the title of the property
- `<modid>.config.data.<DataClassName>.<property_name>:help` for the tooltip of the property

## Undefined Keys
When an automatically mapped translation key is not defined, Simple Config is smart enough to not display the key as a placeholder.
- For config entries/groups/categories, the entry name (as it would be used in commands) is displayed
- For enum values, the values' `.name()` is used
- For tooltip keys, no tooltip is shown

## Documentation Comments
Simple Config files use the YAML format. While the YAML format doesn't have an official documentation comment syntax, Simple Config defines documentation comments in config files as those starting with two number/hash symbols (that is, `##`, instead of `#`, which is a normal YAML comment) (see [[Config Files]]).

Simple Config uses this distinction to preserve user comments in files, while being able to correct/update/translate documentation comments in config files every time it writes them again.

Besides the type hints Simple Config always provides for all entries, entries with defined translation keys for either title or tooltips will have a translated documentation comment with the contents of these descriptions in the config file. This way, players editing the file will have access to the same information as players using the config menu.

Whenever a player changes their language, all config files are rewritten to update their documentation comments, if specific translations for the new language exist.

This also happens at startup, since, when config files are first created, translation keys are not yet loaded by Minecraft. Simple Config performs a second update of the config files once translation keys are loaded. This can be observed if Minecraft happens to crash before translation keys are loaded, since, on that event, config files will only have entry type hints.

## Translation Debug Mode
Simple Config has a translation debug mode, which can be enabled in its own client config, within the advanced group. This entry is not persistent, meaning you can't leave it on accidentally. Once activated, all config entries will display their translation keys in the menu, along with a status marker stating if their translation exists.

![Translation Debug Mode](https://github.com/endorh/simple-config/blob/docs/wiki/images/translation_debug_mode.png?raw=true)

This can be useful to find untranslated config entries.

## Examples
For an example, see Simple Config's [English translations file](https://github.com/endorh/simple-config/blob/1.19/src/main/resources/assets/simpleconfig/lang/en_us.json#L83).