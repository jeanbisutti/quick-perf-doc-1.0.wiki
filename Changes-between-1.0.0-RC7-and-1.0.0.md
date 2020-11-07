
# 🚀 New features and improvements

## General
* [Add configurable verbosity of the annotation display](./Limit-console-verbosity) @kanedafromparis (idea) & @FTarfasse (implementation)
* When an unexpected QuickPerf exception happens, display a link on the console to create a pre-filled Github issue @jeanbisutti
* Improve Readme @kanedafromparis

## Core
* Add Javadoc to core annotations @FTarfasse

## JVM
* Add Javadoc to JVM annotations @FTarfasse
* Ability to enable JDK Flight Recording with OpenJDK JDK 8 @jeanbisutti
* Display JVM info in the error report when QuickPerf can't enable JFR profiling @jeanbisutti
* Fix wording: Java Mission Control replaced with JDK Mission Control @jeanbisutti
* Bump JMC from 7.0.0 to 7.1.1 @jeanbisutti
* Add heap allocation non-regression test for JUnit 4.5 @jeanbisutti

## SQL
* Add automatic configuration advice: when something is not well configured to have working SQL annotations, QuickPerf displays configuration advice on the console @jeanbisutti
* Add Spring Boot 1 and Spring Boot 2 starters to ease configuration @jeanbisutti
* Add [ExpectJdbcQueryExecution](./@ExpectJdbcQueryExecution) and [ExpectMaxJdbcQueryExecution](./@ExpectMaxJdbcQueryExecution)  annotations @jeanbisutti
* Add [DisableStatements](./@DisableStatements) and [EnableStatements](./@EnableStatements) annotations @jeanbisutti
* Add [ExpectMaxInsert](./@ExpectMaxInsert) annotation @MrSnix
* Add [ExpectMaxDelete](./@ExpectMaxDelete) annotation @navkumar258
* Add [ExpectMaxUpdate](./@ExpectMaxUpdate)  annotation @FTarfasse
* Add suggestion to enable JDBC batching with Hibernate or Spring Boot @MrSnix & @jeanbisutti 
* The error report now contains the database exception and the executed SQL if an improper SQL is executed. @jeanbisutti 
* Add Javadoc to SQL annotations @FTarfasse
* Improve reporting of ExpectMaxQueryExecutionTime annotation @FTarfasse
* Add comment element to EnableQueriesWithoutBindParameters annotation @jeanbisutti
* Provide Hibernate / Testcontainers / QuickPerf example @kanedafromparis [See example repository](https://github.com/quick-perf/quickperf-examples)
* Provide Spring boot / Testcontainers / QuickPerf example @kanedafromparis [See example repository](https://github.com/quick-perf/quickperf-examples)
* Add non regression tests with PostgreSQL and MariaDB with the help of Testcontainers @jeanbisutti
* Bump datasource-proxy dependency from 1.6 to 1.7 @jeanbisutti
* Fix N+1 select issue typo @jeanbisutti
 
## JUnit 5
* [QuickPerf extension can now be automatically registered](JUnit-5#automatically-register-quickperf-extension) @jeanbisutti
* [Add support for dynamic tests](JUnit-5#dynamic-tests) @loicmathieu 

## JUnit 5 & JVM
* Execute only once @BeforeEach and @AfterEach code (from the JVM executing the test method) @loicmathieu 

## Build
* Add JDK 15 build @jeanbisutti
* Ability to deploy with a release profile without having to install with default profile previously @hboutemy
  
# 🐛 Bug fixes

## JVM
* Fix heap allocation measure for JUnit 4.13 and JUnit 4.13.1 @jeanbisutti 

## SQL
* @DisableQueriesWithoutBindParameters: add tests and fix them for SQL statements containing between, update, insert, like and for nested statements @MohamedKaraga
* Fix ClassCastException when execute method is called on Statement @jeanbisutti 
* With a Spring application SQL requests might not be intercepted _(bug found with https://github.com/jeanbisutti/tutorials/tree/master/jhipster/jhipster-microservice/dealer-app_) @jeanbisutti 

#  ⚠️ Breaking changes
## Core
* Remove microSeconds and nanoSeconds elements from ExpectMaxExecutionTime annotation @loicmathieu & @jeanbisutti 

## JVM
* To be able to use the ProfileJvm and ExpectNoJvmIssue annotations, the following dependency has to be added:
```xml
<dependency>
   <groupId>org.quickperf</groupId>
   <artifactId>quick-perf-jfr-annotations</artifactId>
   <version>1.0.0</version>
   <scope>test</scope>
</dependency>
```

## SQL
* Set default value from zero to one for ExpectSelect, ExpectInsert, ExpectUpdate, ExpectDelete, ExpectUpdatedColumn, and ExpectSelectedColumn annotations @jeanbisutti
* Remove DisableCrossJoin and EnableCrossJoin annotations because modern databases replace the cross join @jeanbisutti
* For ExpectMaxQueryExecutionTime annotation, the `value` and `unit` elements are replaced with a `thresholdInMilliSeconds` element. [See this commit](https://github.com/quick-perf/quickperf/commit/bbb561bd1eeeeab228e12688b14a571bfd9592b9)

## JUnit 4
* JUnit 4 dependency has now to be provided @jeanbisutti 

## JUnit 5
* `junit-jupiter-engine` and `junit-platform-launcher` dependencies have now to be provided  @jeanbisutti & @loicmathieu

# 👍 Contributors
@jeanbisutti <br>
@hboutemy <br>
@MohamedKaraga <br>
@FTarfasse <br>
@kanedafromparis <br>
@MrSnix <br>
@loicmathieu <br>
@navkumar258