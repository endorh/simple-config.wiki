Simple Config can automatically wrap other mods' config files and provide them with config menus and commands, as long as they use Forge's Config API.
However, you may instead use the Simple Config API directly to define your config menus.

## Usage
To use the Simple Config API, add the following dependencies and repository to your `build.gradle` script:

```Groovy
def mcVersion = "1.19.2"
def simpleConfigApiVersion = "1.0.0",
    simpleConfigVersion = "1.0.+"
repositories {
    maven {
        url = uri("https://maven.pkg.github.com/endorh/simple-config")
        name = "SimpleConfig"
    }
}
dependencies {
    compileOnly "endorh.simpleconfig:simpleconfig-$mcVersion-api:$simpleConfigApiVersion"
    runtimeOnly fg.deobf("endorh.simpleconfig:simpleconfig-$mcVersion:$simpleConfigVersion")
}
```

Or, if you're using the Kotlin DSL:

```Kotlin
val mcVersion = "1.19.2"
val simpleConfigApiVersion = "1.0.0"
val simpleConfigVersion = "1.0.+"
repositories {
    maven("https://maven.pkg.github.com/endorh/simple-config") {
        name = "SimpleConfig"
    }
}
dependencies {
    compileOnly("endorh.simpleconfig:simpleconfig-$mcVersion-api:$simpleConfigApiVersion")
    runtimeOnly(fg.deobf("endorh.simpleconfig:simpleconfig-$mcVersion:$simpleConfigVersion"))
}
```

## More
Coming soon... For now, you can check the
[`endorh.simpleconfig.demo`](https://github.com/endorh/simple-config/tree/1.19/src/main/java/endorh/simpleconfig/demo)
package.