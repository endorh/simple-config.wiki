*This section assumes you know what [[Config Presets]] and [[Config Hotkeys]] are all about*

Mods and resource packs can provide built-in config presets/hotkeys, so players can use them without any additional setup.

This can be useful to provide several out-of-the-box options for players to set up their playstyle with your mod.
You may think of it as providing multiple default values for your config files.

In the case of hotkeys, it's possible to make some built-in hotkey groups enabled by default, so you can use config hotkeys as a feature.

## Built-in Presets
Built-in presets are just preset files located in the `config-presets` resource location. In addition, similar to how sound resources are declared in a [`sounds.json`](https://minecraft.fandom.com/wiki/Sounds.json), config preset files have to be declared in a `config-presets.json` file.

This JSON file contains a map from mod IDs to maps of config types (in lowercase, i.e., `client`/`server`/`common`) to lists of preset names.
Preset file names must be of the form `<modid>-<type>-<preset_name>.yaml`.

For example, Simple Config's own [`config-presets.json`](https://github.com/endorh/simple-config/blob/1.19/src/main/resources/assets/simpleconfig/config-presets.json) simply declares a single preset for its own client config:

```json
{
  "simpleconfig": {
    "client": [
      "test-preset"
    ]
  }
}
```

which registers the [`simpleconfig-client-test-preset.yaml`](https://github.com/endorh/simple-config/blob/1.19/src/main/resources/assets/simpleconfig/config-presets/simpleconfig-client-test-preset.yaml) file in Simple Config's [`config-presets`](https://github.com/endorh/simple-config/tree/1.19/src/main/resources/assets/simpleconfig/config-presets) resource path.

The easiest way to create built-in presets is copying a normal preset file you can generate with Simple Config into the `config-presets` directory, and adding it to your `config-presets.json` file.

## Built-in Hotkeys
Similar to config presets, built-in hotkeys are just hotkey groups saved into files, located in the `config-hotkeys` resource path, and listed in a `config-hotkeys.json` file.

This JSON file however has two main keys:
- `groups`: A list of names of hotkey group files within the `config-hotkeys` path.
- `default_groups`: A list of names of hotkey group files within the `config-hotkeys` path, which will be enabled by default.

The names should not include the `.yaml` extension.

The groups registered in the `default_groups` list, will be enabled by default. Once a group is enabled by default, it won't be reenabled again, as it's added to a list of already auto-enabled groups. This means that a group can only be automatically enabled once, unless the player resets their hotkeys by deleting its own `simpleconfig-hotkeys.yaml` file.

As an example, you can see Simple Config's own [`config-hotkeys.json`](https://github.com/endorh/simple-config/blob/1.19/src/main/resources/assets/simpleconfig/config-hotkeys.json) file. Notice that the source file is commented (by changing the keys), since Simple Config doesn't define any built-in config hotkeys.

```json
{
  "groups": [
    "test-group"
  ],
  "default_groups": [
    "default-group"
  ]
}
```

This would register the hotkey group files `test-group.yaml` and `default-group.yaml` within the [`config-hotkeys`](https://github.com/endorh/simple-config/tree/1.19/src/main/resources/assets/simpleconfig/config-hotkeys) resource path, and automatically enable the hotkeys within `default-group.yaml`.

***
Keep in mind that the spec of saved hotkey group files is not meant for manual editing. The only recommended way to create hotkey group files is by using Simple Config's hotkey menu (see [[Config Hotkeys]]).