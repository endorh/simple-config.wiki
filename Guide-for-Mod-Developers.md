Simple Config can automatically wrap other mods' config files and provide them with config menus and commands, as long as they use Forge's Config API.
However, you may instead use the Simple Config API directly to define your config menus.

If that is the case, you may be interested in the following topics:
* [[Adding as a Dependency]]
* [[API]]
  * [[Builder API]]
  * [[Annotation API]]
  * [[Kotlin API]]
* [[Entry Types]]
  * [[Advanced Entry Types]]
  * [[Custom Entry Types]]
* [[Entry Tags]]
* [[Baking Tricks]]
* [[Customization]]
* [[Built in Presets and Hotkeys]]
* [[Translating Config Menus]]

## Samples
Simple Config has a few demos:
- [`DemoConfigCategory`](https://github.com/endorh/simple-config/blob/1.19/src/main/java/endorh/simpleconfig/demo/DemoConfigCategory.java#L55), a commented demo config category showcasing the Builder Java API
- [`DemoDeclarativeConfigCategory`](https://github.com/endorh/simple-config/blob/1.19/src/main/java/endorh/simpleconfig/demo/DemoDeclarativeConfigCategory.java#L43), a commented demo config category showcasing the Annotation Java API
- [`ClientKonfig`](https://github.com/endorh/simple-config/blob/1.19/kotlinTest/src/main/kotlin/endorh/simplekonfig/konfig/ClientKonfig.kt), a basic showcase of the Kotlin API