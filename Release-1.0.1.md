
# 🚀 Improvements

## General
* [Add configurable verbosity of the annotation display](./Limit-console-verbosity) [*@kanedafromparis*](https://github.com/kanedafromparis) (idea) & [*@FTarfasse*](https://github.com/FTarfasse) (implementation)
* When an unexpected QuickPerf exception happens, display a link on the console to create a pre-filled Github issue [*@jeanbisutti*](https://github.com/jeanbisutti)
* Improve Readme [*@kanedafromparis*](https://github.com/kanedafromparis)
 
## JUnit 5
* [QuickPerf extension can now be automatically registered](JUnit-5#automatically-register-quickperf-extension) [*@jeanbisutti*](https://github.com/jeanbisutti)
* [Add support for dynamic tests](JUnit-5#dynamic-tests) [*@loicmathieu*](https://github.com/loicmathieu) 

## JUnit 5 & JVM
* Execute only once @BeforeEach and @AfterEach code (from the JVM executing the test method) [*@loicmathieu*](https://github.com/loicmathieu) 

# 🐛 Bug fixes

## JVM
* Fix heap allocation measure for JUnit 4.13 and JUnit 4.13.1 [*@jeanbisutti*](https://github.com/jeanbisutti) 

## SQL
* @DisableQueriesWithoutBindParameters: add tests and fix them for SQL statements containing between, update, insert, like and for nested statements [*@MohamedKaraga*](https://github.com/MohamedKaraga)
* Fix ClassCastException when execute method is called on Statement [*@jeanbisutti*](https://github.com/jeanbisutti) 
* With a Spring application SQL requests might not be intercepted _(bug found with https://github.com/jeanbisutti/tutorials/tree/master/jhipster/jhipster-microservice/dealer-app_) [*@jeanbisutti*](https://github.com/jeanbisutti) 

# 🚧 Build & CI

# 👍 Contributors

[@archyoshi](https://github.com/archyoshi) <br>

[@jeanbisutti](https://github.com/jeanbisutti) <br>

[@loicmathieu](https://github.com/loicmathieu)