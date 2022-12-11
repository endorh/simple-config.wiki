Besides automatically mapped backing fields in Java, and delegated properties in Kotlin, there are a few more things you can do to bake config values after any config modifications.

## Secondary backing fields
In Java, you may use the methods `addField` or `add_field` on entries to bind another field with a transformed value, or even transform the main backing field.

Float and double entries have a `bakeScale` method, useful if you want to prescale the baked value for the entry. For example, you could multiply time measures in seconds by 20 before baking them to use them in ticks from your code.

## Baking methods
If you define a `bake` method in your config class (or override the `bake` method in Kotlin), you'll be able to perform your own baking actions every time the config is modified, like for example precomputing some values that depend on config entries.

## Kotlin API features
### Baked properties
With the Kotlin API, you can also easily define baked properties with the `baked` delegate provider, which, similar to `lazy`, receives an initializer that computes the value of the entry, but this initializer is run after every config change (after all normal properties have been updated).

### Transformed properties
Similar to baked properties, you can call `transform` on entries to provide a transforming function that will be applied before saving the entry's value in the property.