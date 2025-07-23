In case you need a custom jOOQ generator, you should IMO put it in a distinct subproject, and then simply use:

```kotlin
dependencies {
  jooqCodegen(project(":custom-jooq-generator"))
}
```

If you want to keep it in the same project, you can create a new source set, and then use it preferably _instead of_ the `jooqCodegen`:

```kotlin
val jooqCodegen by sourceSets.registering

dependencies {
    "jooqCodegenImplementation"("org.jooq:jooq-codegen:$jooqVersion")
    "jooqCodegenRuntimeOnly"("org.postgresql:postgresql:$postgresqlVersion")
}
tasks {
    jooq {
        classpath = jooqCodegen.map { it.runtimeClasspath }
    }
}
```