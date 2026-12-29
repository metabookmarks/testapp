# testapp

A Scala 3 sbt project (`0.1.0-SNAPSHOT`).

## Prerequisites

- **Scala**: `3.1.3`
- **sbt**: `1.7.1`

## Usage

- Compile the project:
  ```sh
  sbt compile
  ```
- Run the application:
  ```sh
  sbt run
  ```
- Run the test suite:
  ```sh
  sbt test
  ```
- Start a Scala 3 REPL:
  ```sh
  sbt console
  ```

## Dependencies & Configuration

- Configured with `sbt-github-packages` (`githubOwner := "metabookmarks"`) to resolve `"testlib" %% "testlib" % "0.1.0-SNAPSHOT"`.
- Uses [MUnit](https://scalameta.org/munit/) (`0.7.29`) for testing.

For more information on the Scala 3 sbt setup, see the [scala3-example-project](https://github.com/scala/scala3-example-project/blob/main/README.md).
