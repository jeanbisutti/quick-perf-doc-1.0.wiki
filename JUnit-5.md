# 🚩 Table of contents
[Dependencies](#Dependencies)<br>

[Annotations](#Annotations)<br>

[Dynamic Tests](#Dynamic-Tests)<br>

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

You can use the [core](Core-annotations) and [JVM](JVM-annotations) annotations by adding `@QuickPerfTest` on the test class.

Want to use [SQL annotations](SQL-annotations) with Spring5? Please read [this](Spring#spring-and-junit-5).

## Dynamic Tests
Quickperf supports JUnit5 [Dynamic Tests](Dynamic-Tests), be sure to read the doc before using them.


## Project examples
QuickPerf / JUnit 5 project examples:
* [jvm-junit5](https://github.com/quick-perf/quickperf-examples/tree/master/jvm-junit5)
* [hibernate-junit5](https://github.com/quick-perf/quickperf-examples/tree/master/hibernate-junit5)
* [springboot-junit5](https://github.com/quick-perf/quickperf-examples/tree/master/springboot-junit5)
* [testcontainers-springboot-junit5](https://github.com/quick-perf/quickperf-examples/tree/master/tc-springboot-junit5)
* [micronaut-hibernate-jpa](https://github.com/quick-perf/quickperf-examples/tree/master/micronaut-hibernate-jpa)
* [micronaut-data-jdbc](https://github.com/quick-perf/quickperf-examples/tree/master/micronaut-data-jdbc)
* [quarkus](https://github.com/quick-perf/quickperf-examples/tree/master/quarkus)