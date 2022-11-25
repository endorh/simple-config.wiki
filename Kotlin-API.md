For mods written in Kotlin, Simple Config provides a much cleaner API using Kotlin features.

### Declaring Config Files
Config files in Kotlin are associated with an `object` that inherits a special type, `SimpleKonfig`.

Unfortunately, defining an object is not enough to define a config file, as there's no guarantee that the object will be initialized at all if it's not reachable from the mod's constructor. To register your config object as a config file, simply call `SimpleKonfig.buildAndRegister(YourConfigObject)` from your mod's constructor.

### Declaring Config Entries
Declaring config entries inside a config object is as simple as declaring delegated properties in it using the delegates provided by the factory methods from the package `endorh.simpleconfig.konfig.builders.*`.

### Declaring Categories/Groups
To declare a config category/group within your config object, simply create a nested object extending from `category` or `group`, (type aliases for `KonfigCategory` and `KonfigGroup`).

### Tips
- You can define a `typealias` to access your config object with a single letter/short name, like `C`, if that's your style.
- You can define *baked* properties, computed from the others after each config file change, by using the `baked` delegate.
- Likewise, you may transform an entry into a different type for the uses of your property, by using `baked` as an extension method for entries,
passing a lambda that transforms the value into the value you want to be accessible from the property on the code side.

## Demo
You may take inspiration from Simple Config's own
[test config file](https://github.com/endorh/simple-config/blob/1.19/kotlinTest/src/main/kotlin/endorh/simplekonfig/konfig/ClientKonfig.kt) 
using the Kotlin API, or the example included in the documentation for [`SimpleKonfig`](https://github.com/endorh/simple-config/blob/1.19/src/kotlinApi/kotlin/endorh/simpleconfig/konfig/SimpleKonfig.kt#L302).

***

**Is that all?**

*Yes, congratulations on using a good programming language.*
You may read about entry types on their own [[section|Entry Types]].