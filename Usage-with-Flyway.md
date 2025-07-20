My database schemas are often managed using Flyway migrations.
In this case, I generally set up a task dependency so that running the `jooq` task will first run the Flyway migrations:

```kotlin
tasks {
    jooq {
        dependsOn(flywayMigrate)
    }
}
```

Note that this means that the database connection can no longer be configured using command-line options (`--url=...`), as they would only apply to `jooq` and not to `flywayMigrate`; so I also configure the `url`, `user`, and `password` for both Flyway and jOOQ to be the same, and generally based on Gradle properties:

```kotlin
val dbUrl = providers.gradleProperty("db.url").orElse("jdbc:postgresql:my_app")
val dbUser = providers.gradleProperty("db.user").orElse("my_app")
val dbPassword = providers.gradleProperty("db.password").orElse("my_app")

// Configuration of Flyway is left as an exercise ;-)

tasks {
    jooq {
        dependsOn(flywayMigrate)

        url = dbUrl
        user = dbUser
        password = dbPassword
    }
}
```

This plugin has been designed to work well with the [net.ltgt.flyway](https://plugins.gradle.org/plugin/net.ltgt.flyway) plugin, but should also work with Flyway's official plugin.

With the `net.ltgt.flyway` plugin, you can also wire the `jooq` properties to the `flyway` extension:

```kotlin
tasks {
    jooq {
        dependsOn(flywayMigrate)

        url = flyway.url
        user = flyway.user
        password = flyway.password
    }
}
```

This approach should also be usable with other database schema managers, such as Liquibase.
