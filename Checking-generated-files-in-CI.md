As soon as you check generated files into your repository, you should set up verification steps in CI make sure it's up-to-date.
This is actually only applicable if you manage the database schema using migrations, e.g. [[using Flyway|Usage-with-Flyway]].

In this case, you will want to:

1. spin up a database
2. run the migrations (this can be done automatically by the next step, see [[Usage with Flyway|Usage-with-Flyway]])
3. run the `jooq` task
4. check if any file in `src/main/jooq` has been modified, added, or deleted, compared to your repository

Using GitHub Actions, this could look like the following (disclaimer: not tested!)

```yaml
jobs:
  # ...
  check-jooq:
    runs-on: ubuntu-latest
    # 1. Spin up a database
    services:
      postgres:
        image: postgres:17
        env:
          POSTGRES_PASSWORD: postgres
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432
    steps:
      # ... Checkout, setup Java, setup Gradle ...
      
      # 2. Run the migrations, if not done automatically by the jooq task below

      # 3. Run the jooq task
      # Pass the appropriate additional properties to connect to the Postgresql database
      - run: ./gradlew jooq

      # 4. Check if file in src/main/jooq has been modified, added, or deleted
      - run: |
          test -z "$(git ls-files --deduplicate --deleted --modified --others --exclude-standard -- src/main/jooq)"
```
