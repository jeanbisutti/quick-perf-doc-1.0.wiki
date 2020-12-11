
# 🚀 Improvements

## General
* Fix wording on the console: _performance property_ => _performance-related property_ [*@jeanbisutti*](https://github.com/jeanbisutti)
 
## JUnit 5
* Support [Test Templates](https://junit.org/junit5/docs/current/user-guide/#writing-tests-test-templates). QuickPerf now works with _@ParameterizedTest_ and _@RepeatedTest_ [*@loicmathieu*](https://github.com/loicmathieu) 

# 🐛 Bug fixes

## JUnit 4 & Spring
* _QuickPerfSpringRunner_ did not call the Spring _TestExecutionListener_ instances _before_ the test method execution. [Fixed bug example](https://github.com/quick-perf/quickperf/pull/134)  [*@jeanbisutti*](https://github.com/jeanbisutti)

* _QuickPerfSpringRunner_ did not call the Spring _TestExecutionListener_ instances _after_ the test method execution. [Fixed bug example](https://github.com/quick-perf/quickperf/pull/135)
 [*@jeanbisutti*](https://github.com/jeanbisutti)

## SQL
* _@DisableQueriesWithoutBindParameters_ should not detect the join as unbind parameter [*@archyoshi*](https://github.com/archyoshi)

# 🚧 Build & CI
* Replace _Travis CI_ with _GitHub Actions_ [*@jeanbisutti*](https://github.com/jeanbisutti) 

* Bump _Testcontainers_ fixing a [macOS issue](testcontainers/testcontainers-java#3166) [*@jeanbisutti*](https://github.com/jeanbisutti) 

* Execute _Testcontainers_ tests in the CI [*@jeanbisutti*](https://github.com/jeanbisutti) 

# 👍 Contributors

[@archyoshi](https://github.com/archyoshi) <br>

[@jeanbisutti](https://github.com/jeanbisutti) <br>

[@loicmathieu](https://github.com/loicmathieu)