# 🚩 Table of contents
[Dependencies](#Dependencies) <br> 

[Annotations](#Annotations) <br> 

[Automatically register QuickPerf extension](#Automatically-register-QuickPerf-extension) <br> 

[Dynamic Tests](#Dynamic-Tests) <br> 

[Project examples](#Project-examples)


## Dependencies
⚠️ **_JUnit 5 >= 5.6.0 is required_**

You can use JUnit 5 and QuickPerf [BOM files](https://dzone.com/articles/the-bill-of-materials-in-maven).

In the case of Maven, you can use the following dependency management:

```xml
 <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.junit</groupId>
                <artifactId>junit-bom</artifactId>
                <version>5.7.0</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
            <dependency>
                <groupId>org.quickperf</groupId>
                <artifactId>quick-perf-bom</artifactId>
                <version>1.0.0</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
 </dependencyManagement>
```

Then, add the following QuickPerf dependency in your POM file:
```xml
 <dependency>
     <groupId>org.quickperf</groupId>
     <artifactId>quick-perf-junit5</artifactId>
     <scope>test</scope>
 </dependency>
```

## Annotations

You can use the [core](Core-annotations) and [JVM](JVM-annotations) annotations (except the profiling annotations by adding `@QuickPerfTest` on the test class.

Want to use [SQL annotations](SQL-annotations) with Spring5? Please read [this](Spring#spring-and-junit-5).

# QuickPerf test

A QuickPerf test executes QuickPerf annotations. With JUnit 5, you can transform your tests into QuickPerf tests in two ways.

## @QuickPerfTest
Add `QuickPerfTest` annotation the test classes.


## Automatically register QuickPerf extension
JUnit 5 can automatically register QuickPerf extension. So, with this mechanism, you don't have to add `QuickPerfTest` annotation on the test methods.

To enable the automatic extension registering, add a `junit-platform.properties` file in `src/test/resources`. After that, add the following line to this file:
```
junit.jupiter.extensions.autodetection.enabled=true
```

## Dynamic Tests
With JUnit 5, you can create a test method that creates other tests, this particular method is a test factory and it creates dynamic tests.

You can use Quickperf annotations on a test factory methods, be aware that in this case, 
the annotation apply to all dynamic tests created by the test factory method, not on the test factory method on itself.

The following example will fail:

```java
@ExpectSelect(2)
@TestFactory
public List<DynamicTest> execute_two_select_but_five_select_expected() {
    List<DynamicTest> dynamicTests = new ArrayList<>();
    dynamicTests.add(DynamicTest.dynamicTest("Dynamic test 1", () -> {
        Query query = entityManager.createQuery("FROM " + Book.class.getCanonicalName());
        query.getResultList();
    }));
    dynamicTests.add(DynamicTest.dynamicTest("Dynamic test 2", () -> {
        Query query = entityManager.createQuery("FROM " + Person.class.getCanonicalName());
        query.getResultList();
    }));
    return dynamicTests;
}
```

The `@ExpectSelect(2)` annotation will apply to both dynamic tests; as each generates only one query, you will have two failures (one for each test).
The correct usage would have been `@ExpectSelect(1)`.


## Project examples
QuickPerf / JUnit 5 project examples:
* [jvm-junit5](https://github.com/quick-perf/quickperf-examples/tree/master/jvm-junit5)
* [hibernate-junit5](https://github.com/quick-perf/quickperf-examples/tree/master/hibernate-junit5)
* [springboot-junit5](https://github.com/quick-perf/quickperf-examples/tree/master/springboot-junit5)
* [testcontainers-springboot-junit5](https://github.com/quick-perf/quickperf-examples/tree/master/tc-springboot-junit5)
* [micronaut-hibernate-jpa](https://github.com/quick-perf/quickperf-examples/tree/master/micronaut-hibernate-jpa)
* [micronaut-data-jdbc](https://github.com/quick-perf/quickperf-examples/tree/master/micronaut-data-jdbc)
* [quarkus](https://github.com/quick-perf/quickperf-examples/tree/master/quarkus)