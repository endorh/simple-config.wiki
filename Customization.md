There are a few customization points in Simple Config menus.

## Background texture
Each config category can have its own background texture. This is configured with the `withBackground` method in the Java API, as an argument to the `@ConfigClass` and `@Category` annotations, or as a constructor parameter in the Kotlin API.

The config file itself can also have a background texture, used for all categories as default.
By default, config menus are semitransparent when opened in-game. If you want to display the texture even when opened in-game, you may use `withSolidInGameBackground` at the config file.

The background textures are tiled to fill the whole screen, as the dirt texture is used in most of Minecraft menu screens. By default, Simple Config uses the `oak_planks` texture as background. Note that textures are always darkened to improve readability.

<img src="https://github.com/endorh/simple-config/blob/docs/wiki/images/oak_background.png?raw=true" alt="Default background texture" height="240px"/>

## Category Icons and Colors
Config Categories can display a colored tab button, with an optional icon. This is done with the `withColor` and `withIcon` methods in the builder API, or with constructor parameters in the Kotlin API.

In the annotation API a color can be specified as an argument to the `@ConfigClass` and `@Category` annotations. For the icon, you may define a `getIcon` method returning an `Icon`, annotated with `@Bind` to provide an icon.

![Tab buttons of the Minecraft options menu](https://github.com/endorh/simple-config/blob/docs/wiki/images/minecraft_tab_buttons.png?raw=true)

The config file itself also has this methods, which apply to the *default*/*fallback* category.
If you do not like having the fallback category, simply define all entries in an explicit category.

Simple Config defines its own [`Icon`](https://github.com/endorh/simple-config/blob/1.19/src/api/java/endorh/simpleconfig/api/ui/icon/Icon.java) class, with quite a few useful [subclasses](https://github.com/endorh/simple-config/tree/1.19/src/api/java/endorh/simpleconfig/api/ui/icon), and an `IconBuilder` utility.
For an example on how to create `Icon` objects from a texture file and coordinates, see [`SimpleConfigIcons`](https://github.com/endorh/simple-config/blob/1.19/src/api/java/endorh/simpleconfig/api/ui/icon/SimpleConfigIcons.java), where all Simple Config icons from the [`config_menu.png`](https://github.com/endorh/simple-config/blob/1.19/src/main/resources/assets/simpleconfig/textures/gui/simpleconfig/config_menu.png) texture are defined. These built-in icons are also a part of the API, and you're free to use them.

### Icons in entries
Some entries let you provide custom icons, namely:
- Pair/Triple entries can display an icon separating their subentries.
- Bean/Data Class entries can have a dynamic title icon.

## Syntax Highlighting in entries
You can define your own `TextFormatter` for serializable entries. This is explained in the [[Custom Entry Types]] section.

![Compound entry](https://github.com/endorh/simple-config/blob/docs/wiki/images/entries/compound.png?raw=true)
![Pattern entry](https://github.com/endorh/simple-config/blob/docs/wiki/images/entries/pattern.png?raw=true)

## Custom Command Root
All config menus provided by Simple Config can be accessed with commands (see [[Config Commands]]).
These makes the configuration for all mods, and Minecraft itself be accessible from a single root command, `/config`.

![Default /config command](https://github.com/endorh/simple-config/blob/docs/wiki/images/command_config.png?raw=true)

However, if you want, you may also host the config commands for your mod at another command root. To achieve this, use the `withCommandRoot` method on the config file.
This won't prevent players from accessing the commands for your mod from the `/config` command though.