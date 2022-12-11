To use Simple Config in your mod, you need to add it as a dependency in your buildscript (either `build.gradle` or `build.gradle.kts`).

In addition, unless you want to [[use Simple Config as an optional dependency|Using as a Soft Dependency]], you'll also need to list Simple Config as a dependency in your `mods.toml` file, to properly report missing dependencies to players, rather than crashing obscurely when running your mod without Simple Config.

* [**Simple Config Artifacts**](#simple-config-artifacts)
* [**Minecraft Versions**](#minecraft-versions)
* [**Adding as a Dependency in `mods.toml`**](#adding-as-a-dependency-in-modstoml)
* [**GitHub Packages**](#github-packages)
  * [**Adding the Java API as a Dependency**](#adding-the-java-api-as-a-dependency)
  * [**Adding the Kotlin API as a Dependency**](#adding-the-kotlin-api-as-a-dependency)

## Simple Config Artifacts
Simple Configs publishes 3 different artifacts:
* **Simple Config API**: the Java API for Simple Config, which includes the [[builder|Builder API]] and [[annotation|Annotation API]] APIs.
* **Simple Konfig API**: the [[Kotlin API]] for Simple Config. You should use this instead of the Java API if you're using Kotlin in your mod.
* **Simple Config**: the mod itself. You'll need this artifact at runtime to actually create the config files/menus.

Each artifact contains those above them, that is. The Kotlin API includes the Java API (as it's just an extension of it), and the mod includes both APIs (although never loads the Kotlin API, unless a mod using Kotlin does, since Simple Config doesn't assume Kotlin is available).

This means you should only compile against one of the 3 artifacts, and rely on the mod at runtime.

***

While possible, you shouldn't compile against the mod itself, rather than the API, to keep backwards ABI compatibility. If you must, please specify a strict version number, up to the minor version in your `mods.toml` so players don't get hard to trace errors due to ABI mismatch.

You should also not shadow the API in your jar, or at least not relocate its packages, as this would break your config files.
Shadowing the entire mod is also a bad idea.

## Minecraft Versions
Simple Config publishes different artifacts for each major Minecraft version it supports.

The artifact names include their target Minecraft version in their name.
You can see which artifacts are available in the [packages list](https://github.com/endorh/simple-config/packages/) of this repository.

## Adding as a Dependency in `mods.toml`
Replacing `<yourmodid>` by your mod ID, you can include the following declaration at the end of your `mods.toml` file:

```Toml
[[dependencies.<yourmodid>]]
    modId="simpleconfig"
    versionRange="[1.0,2.0)"
    mandatory=true
    ordering="NONE"
    side="BOTH"
```

This isn't necessary if you want to [[use Simple Config as an optional dependency|Using as a Soft Dependency]]. However, keep in mind that this has its own drawbacks.

## GitHub Packages
Simple Config is hosted as a maven artifact at this GitHub repository.
Unfortunately, the GitHub Packages service [does not support unauthenticated read access to public maven repositories](https://github.com/orgs/community/discussions/26634) as of now, so you will need any GitHub PAT with `read:packages` permission.

The author of this mod has decided to publish a `read:packages` only GitHub PAT you can use in your own builds, given the lack of involvement from GitHub in the matter. This means you may simply copy the declarations below into your buildscript to resolve the dependency.

***

### Adding the Java API as a Dependency

<details><summary>Using Groovy Gradle (<code>build.gradle</code>)</summary>

```Groovy
def mcVersion = "1.19.2"
def simpleConfigApiVersion = "1.0.0",
    simpleConfigVersion = "1.0.+"

repositories {
    maven {
        url = uri("https://maven.pkg.github.com/endorh/simple-config")
        name = "SimpleConfig"
        credentials {
            username = "gradle" // Not important, must not be empty
            // read:packages only GitHub token published by Endor H
            // You may as well use your own, until GitHub supports unauthenticated maven read access
            //   https://github.com/orgs/community/discussions/26634#discussioncomment-3252637
            password = "\u0067hp_SjEzHOWgAWIKVczipKZzLPPJcCMHHd1LILfK"
        }
        content {
            // Improve dependency resolution speed, by explicitly declaring the only hosted group
            includeGroup("endorh.simpleconfig")
        }
    }
}

dependencies {
    // Compile against the API for stability
    compileOnly "endorh.simpleconfig:simpleconfig-$mcVersion-api:$simpleConfigApiVersion"
    // Run with the deobfuscated mod
    runtimeOnly fg.deobf("endorh.simpleconfig:simpleconfig-$mcVersion:$simpleConfigVersion")
}

```
</details>
<details><summary>Using the Kotlin Gradle DSL (<code>build.gradle.kts</code>)</summary>

```Kotlin
val mcVersion = "1.19.2"
val simpleConfigApiVersion = "1.0.0"
val simpleConfigVersion = "1.0.+"

repositories {
    maven("https://maven.pkg.github.com/endorh/simple-config") {
        name = "SimpleConfig"
        credentials {
            username = "gradle" // Not important, must not be empty
            // read:packages only GitHub token published by Endor H
            // You may as well use your own, until GitHub supports unauthenticated maven read access
            //   https://github.com/orgs/community/discussions/26634#discussioncomment-3252637
            password = "\u0067hp_SjEzHOWgAWIKVczipKZzLPPJcCMHHd1LILfK"
        }
        content {
            // Improve dependency resolution speed, by explicitly declaring the only hosted group
            includeGroup("endorh.simpleconfig")
        }
    }
}

dependencies {
    // Compile against the API for stability
    compileOnly("endorh.simpleconfig:simpleconfig-$mcVersion-api:$simpleConfigApiVersion")
    // Run with the deobfuscated mod
    runtimeOnly(fg.deobf("endorh.simpleconfig:simpleconfig-$mcVersion:$simpleConfigVersion"))
}
```
</details>

***

### Adding the Kotlin API as a Dependency

<details><summary>Using Groovy Gradle (<code>build.gradle</code>)</summary>

```Groovy
def mcVersion = "1.19.2"
def simpleConfigApiVersion = "1.0.0",
    simpleConfigVersion = "1.0.+"

repositories {
    maven {
        url = uri("https://maven.pkg.github.com/endorh/simple-config")
        name = "SimpleConfig"
        credentials {
            username = "gradle" // Not important, must not be empty
            // read:packages only GitHub token published by Endor H
            // You may as well use your own, until GitHub supports unauthenticated maven read access
            //   https://github.com/orgs/community/discussions/26634#discussioncomment-3252637
            password = "\u0067hp_SjEzHOWgAWIKVczipKZzLPPJcCMHHd1LILfK"
        }
        content {
            // Improve dependency resolution speed, by explicitly declaring the only hosted group
            includeGroup("endorh.simpleconfig")
        }
    }
}

dependencies {
    // Compile against the API for stability
    compileOnly "endorh.simpleconfig:simplekonfig-$mcVersion-api:$simpleConfigApiVersion"
    // Run with the deobfuscated mod
    runtimeOnly fg.deobf("endorh.simpleconfig:simpleconfig-$mcVersion:$simpleConfigVersion")
}

```
</details>
<details><summary>Using the Kotlin Gradle DSL (<code>build.gradle.kts</code>)</summary>

```Kotlin
val mcVersion = "1.19.2"
val simpleConfigApiVersion = "1.0.0"
val simpleConfigVersion = "1.0.+"

repositories {
    maven("https://maven.pkg.github.com/endorh/simple-config") {
        name = "SimpleConfig"
        credentials {
            username = "gradle" // Not important, must not be empty
            // read:packages only GitHub token published by Endor H
            // You may as well use your own, until GitHub supports unauthenticated maven read access
            //   https://github.com/orgs/community/discussions/26634#discussioncomment-3252637
            password = "\u0067hp_SjEzHOWgAWIKVczipKZzLPPJcCMHHd1LILfK"
        }
        content {
            // Improve dependency resolution speed, by explicitly declaring the only hosted group
            includeGroup("endorh.simpleconfig")
        }
    }
}

dependencies {
    // Compile against the API for stability
    compileOnly("endorh.simpleconfig:simplekonfig-$mcVersion-api:$simpleConfigApiVersion")
    // Run with the deobfuscated mod
    runtimeOnly(fg.deobf("endorh.simpleconfig:simpleconfig-$mcVersion:$simpleConfigVersion"))
}
```
</details>