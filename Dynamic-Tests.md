*JUnit 5 Dynamic Tests*

With JUnit 5, you can create a test method that creates other tests, this special method is a test factory and it creates dynamic tests.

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

The `@ExpectSelect(2)` annotation will apply to both dynamic tests, as each generates only one query you will have two failures (one for each test).
The correct usage would have been `@ExpectSelect(1)`.