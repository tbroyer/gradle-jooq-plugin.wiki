In case you need a custom jOOQ [generator](https://www.jooq.org/doc/latest/manual/code-generation/codegen-advanced/codegen-config-generator/), [generator strategy](https://www.jooq.org/doc/latest/manual/code-generation/codegen-object-naming/codegen-generatorstrategy/), or [database](https://www.jooq.org/doc/latest/manual/code-generation/codegen-advanced/codegen-config-database/codegen-database-name/), and don't want to provide it inline with [in-memory compilation](https://www.jooq.org/doc/latest/manual/code-generation/codegen-in-memory-compilation/) (for many good reasons), you should IMO put it in a distinct subproject, and then simply use it as a dependency:

```kotlin
dependencies {
  jooqCodegen(project(":custom-jooq-generator"))
}
```

If you want to keep it in the same project, you can create a new source set, and then use it preferably _instead of_ the `jooqCodegen`:

```kotlin
val jooqCodegen = sourceSets.register("jooqCodegen")
// Put your code in src/jooqCodegen/java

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