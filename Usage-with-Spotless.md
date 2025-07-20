I often format my code using [Spotless](https://github.com/diffplug/spotless/tree/main/plugin-gradle#readme).
I then generally set up a task dependency to automatically run Spotless after generating code with the `jooq` task.

```kotlin
tasks {
    jooq {
        finalizedBy("spotlessJava", "spotlessJavaApply")
    }
}
```

(replace with `"spotlessKotlin", "spotlessKotlinApply"` if generating Kotlin code)

There shouldn't be any need to reconfigure Spotless to account for the `src/main/jooq` directory, as it's part of the main source set so should be automatically picked up.

Note that it's important to reference both `spotlessJava` and `spotlessJavaApply`, as the former is responsible for reading and analyzing the code, and the latter only applies the needed changes.
If you forget to reference `spotlessJava`, you risk it running before the `jooq` task, and then analyzing code that'll immediately be replaced, and `spotlessJavaApply` won't do what you expect.

Another approach is to only make sure `spotlessJava` runs after `jooq`, but it's a bit more verbose, and probably not worth it:

```kotlin
tasks {
    jooq {
        finalizedBy("spotlessJavaApply")
    }
    named("spotlessJava") {
        mustRunAfter(jooq)
    }
}
```
