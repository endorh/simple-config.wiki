*If you're using Kotlin in your mod, it's highly recommended you use the [[Kotlin API]] instead, as it's easier and safer to use*

The Simple Config API lets you define 3 config files per mod (one per [[config type|Config Types]]). The first thing you should do is decide which types of config you're going to need (probably only *client*, *server* or both).

To define config files, Simple Config exposes a [builder API](https://en.wikipedia.org/wiki/Builder_pattern), and lets you specify a class that will be *bound* automatically to your config file (in more detail below).

Config files consist of an ordered set of entries, which may be organized in categories (each with their own tab in the menu) and groups (which may contain subgroups without any limitation).

* [**Declaring a Config File**](#declaring-a-config-file)
* [**Config Entries**](#config-entries)
* [**Backing Fields**](#backing-fields)
* [**Translations & Comments**](#translations--comments)
* [**Errors & Tooltips**](#errors--tooltips)
* [**Demo**](#demo)
* [Declarative API](#declarative-api)

## Declaring a Config File
It is recommended you create a class for each of your config files (for instance, `ClientConfig` or `ServerConfig`). Inside that class, create a static method named `register` (or however you wish), and make sure to call this method from the constructor of your mod.

In the case of the client config, you may need to make this call through a `DistExecutor`, to ensure you only declare the client config on the client side
(The server config will need to be defined in both, as clients need to understand the copy they receive (see [[Config Types]])).

You should add a static import to your source file for `endorh.simpleconfig.api.ConfigBuilderFactoryProxy.*`, which exposes all the factory methods necessary to create the builders you'll need.

Then, in your register method call the `config` method, passing in your mod ID, config type and containing class reference, like `config("yourmodid", SimpleConfig.Type.CLIENT, ClientConfig.class)`. This method will return a `SimpleConfigBuilder` object.

Rather than saving this builder object in a variable, you'll want to call methods on it instead, as all of its methods will return itself modified, so you can keep chaining declarations. The most important methods you can call on config builders are `add` and `n`.

- `.add("entry_name", ...)` will add an entry with name `"entry_name"` to the config
- `.n(category("category_name")...)` will add a category with name `"category_name"` to the config
- `.n(group("group_name")...)` will add a group with name `"group_name"` to the config

Both the `category` and `group` factory methods return each a specific builder object you may use to add entries/subgroups to the respective category/group (keep in mind that categories can only be added at root level, as they each have a tab in the menu).

***

After you've defined all your config entries/categories/groups, you should end the method chain with a call to `buildAndRegister`, which will finish the setup process to create your config file.

You should add the entries/subgroups for categories and groups within the parentheses of the call to the `n` method of the parent, and each method call
should start a new line, for clarity. Some people prefer to place the dots of a method call split across lines at the end of the line, but I recommend you place them at the start.
For example, your config declaration could be looking like this:

```Java
config("yourmodid", SimpleConfig.Type.CLIENT, ClientConfig.class)
  .add("add_sparkles", yesNo(true))
  .add("sparkly_sparkles", yesNo(true))
  .add("sparklier_sparkles", yesNo(true))
  .n(
    group("sparkles")
      .add("sparkliness", number(100).range(0, 100).slider())
  ).buildAndRegister();
```
*It is highly recommended you configure your code formatter to have a small continuation indent, unless you want to suffer for no reason.*

The recommendation to start a new line for each method call is for your sake. This API is intended to be used with this formatting style, and it won't be pretty otherwise (if you want an *actually pretty* API, use the [[Kotlin API]]).

Another style option is creating a method to declare categories/groups, and call these methods from the `n` call. That ultimately depends on you feeling more comfortable with the declarations being more or less scattered.

## Config entries
As you may have seen in the last example, config entries are created using methods (coming from the `ConfigBuilderFactoryProxy`), and also return builder objects, as you can see in the call to `number(100).range(0, 100).slider()`.

The different entry types provided by this API have their own [[section|Entry Types]].

Config entry builders are actually pretty special builders, as they are immutable. This means all of their methods return modified copies of themselves, so you can reuse builders in any way or form, without fearing side effects. For example, you can use modified copies of the same base builder to define similar entries:

```Java
IntegerEntryBuilder slider1to10 = number(10).range(1, 10).slider();
config("yourmodid", SimpleConfig.Type.CLIENT, ClientConfig.class)
  .add("fuzzyness", slider1to10.withValue(9))
  .add("fuzzier_fuzzyness", slider1to10.withValue(10))
  .buildAndRegister();
```

<details><summary><b>Pro tip</b></summary>

You may not know this, but pressing `Ctrl+Alt+V` (by default) in IntelliJ IDEA will let you extract a variable from whatever is under your caret, even automatically replacing uses of the same expression repeated in the same scope (this action is technically called `Introduce Variable`, and you may find it in the context menu `Refactor This` that appears if you press `Ctrl+Alt+Shift+T`, along with some other useful actions).

You may think this *pro* tip is uncalled for, but considering you don't know the names of the builder type names for each entry type, and that some generic entry type builders in this API may have more than 8 type parameters, you **don't want** to manually write the variable declarations.

*As a personal growth side note, if you have written by hand a variable declaration in Java in the last week, maybe you should consider rethinking how much you invest in increasing your productivity and learning how to use your IDE efficiently. It's your choice to make how fast you switch from unenchanted Stone to Efficiency V Netherite.*
</details>

## Backing fields
At the start of this page, we mentioned that you can bind a class to a config file. What this means is that Simple Config will automatically find static fields of the proper types within the config class you specified when you declared your config, and update them any time the config file is modified.

This strategy of loading the latest config values from the file into fields is called *baking* the config.
Baking config values has many advantages, mainly being:

- Accessing a field is faster than looking up a config entry by name.
- Accessing a field is safer, as you cannot misspell the field name and compile without error.
- Accessing a field is more concise than looking up a config entry by name.

And, since Simple Config automatically does the heavy lifting of updating all backing fields for you, the only additional effort you'll need to make to access baked fields, is declaring them.

### Declaring backing fields
Simple Config will look for static fields with the same name as your config entries in the class you've passed as argument to the `config` method at the beginning of this page.
Similarly, it will look for inner static classes with the same name of your config categories/groups, and match their fields with the entries of the respective category/group.

Declaring backing fields for a config is a delicate step, as they must match the names and types of their entries.
The Simple Config API defines the `@Bind` annotation, which marks fields and inner static classes which are expected to match a config entry/category/group, so a detailed exception can be thrown at load time if they do not.
Using `@Bind` annotations is completely optional, but advised.

Likewise, fields that do not match their entry types will also throw a load time exception that should help you locate the problem.

```Java
public class ClientConfig {
    static void build() {
        config("yourmodid", SimpleConfig.Type.CLIENT, ClientConfig.class)
          .add("sample_entry", string(""))
          .buildAndRegister();
    }
    
    // The @Bind annotation is optional
    @Bind public static String sample_entry;
}
```

## Translations & Comments
You may notice there are no methods in the entry builder types to specify translations or comments for users to understand what the entry does.
This is by design. Instead of letting you type the same twice, one as a string literal in your config file, and another in your translations JSON (if you even consider translating your menu), Simple Config automatically maps translation keys for your config entries.

For example, the config key for an entry named `"multilingual"` at the root of the client config of a mod with ID `"<modid>"` would use as translation keys:
- `"<modid>.config.client.multilingual"` for the title of the entry
- `"<modid>.config.client.multilingual:help"` for the tooltip of the entry

Simple Config is smart enough to simply use the entry name if you haven't defined these keys. The tooltip key is also optional to define.

The comment displayed in the config file is created by appending the tooltip to the title of each entry, so both the menu and the file have
display all possible information to the user, translated if available.

This is explained in its own section, [[Translating Config Menus]], and enables the community to translate config menus of mods to their own languages.

## Errors & Tooltips
You may define specific filters, or provide tooltips dependent on the entry values of entries by using the `error` and `tooltip` methods on entry builders. These accept a lambda function where you can return an optional error message for a certain value for the entry.

This will prevent invalid values from being loaded (replacing them by their defaults), and also help players understand why they cannot set a certain value in the menu.

If you're too lazy, you can also use the `check` method in which you can simply pass a predicate, and Simple Config will display a generic error message for invalid values, but you're encouraged to display proper error messages to the players.

Keep in mind that entry builders are immutable, and you should reuse them if multiple of them have the same shared behavior, for example,

```Java
StringEntryBuilder lowerString = string("").maxLength(40).error(
  s -> !s.equals(s.toLowerCase())
       ? Optional.of(Component.translatable("simpleconfig.config.error.not_lowercase", s))
       : Optional.empty());
config("yourmodid", SimpleConfig.Type.CLIENT, ClientConfig.class)
  .add("name_1", lowerString.withValue("steve"))
  .add("name_2", lowerString.withValue("alex"))
  .buildAndRegister();
```

## Demo
The Simple Config mod includes a working demo category, written with the Java API, which could come in handy as inspiration.

You may even read the source for this demo category [here on GitHub](https://github.com/endorh/simple-config/blob/1.19/src/main/java/endorh/simpleconfig/demo/DemoConfigCategory.java#L55).

The demo also explains advanced features like *baking methods* and *secondary/transformed backing fields*, which can be very useful to access config values more efficiently. It also provides examples of all the different existing [[Entry Types]].

You may also take inspiration from config files of existing mods using the Simple Config API, like Aerobatic Elytra's
[client](https://github.com/endorh/aerobatic-elytra/blob/1.19/src/main/java/endorh/aerobaticelytra/client/config/ClientConfig.java#L20) and 
[server](https://github.com/endorh/aerobatic-elytra/blob/1.19/src/main/java/endorh/aerobaticelytra/common/config/Config.java#L18) configs.

***

## Declarative API
There's also a declarative API based purely in annotations, but it is very limited, and so it's not encouraged.

If you *really* want to see how it looks you may see Simple Config's [demo server category](https://github.com/endorh/simple-config/blob/1.19/src/main/java/endorh/simpleconfig/demo/DemoServerCategory.java), which is defined using this API.

The source for these annotations is in the [`endorh.simpleconfig.api.annotation`](https://github.com/endorh/simple-config/tree/1.19/src/api/java/endorh/simpleconfig/api/annotation) package.