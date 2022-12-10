Simple Config has a base API for declaring configuration files based on a hierarchy of generic builders for config entries.

On top of this builder-based API, Simple Config creates two other APIs. One based in annotations to define config files declaratively from Java, and other based in property delegates for Kotlin mods:

- **[[Builder API]]**
- **[[Annotation API]]**
- **[[Kotlin API]]**

It's important to keep in mind that the Annotation and the Kotlin API are merely wrappers around the base Builder API. Understanding the Builder API is important to make full use of all Simple Config features.