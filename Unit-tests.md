Located at **module-name/src/test/java/**.

These are tests that run on your machine's local Java Virtual Machine (JVM). 

Use these tests to minimize execution time when your tests have no Android framework dependencies or when you can mock the Android framework dependencies.


# JUnit 5

JUnit 5 is the next generation of JUnit. The goal is to create an up-to-date foundation for developer-side testing on the JVM. This includes focusing on Java 8 and above, as well as enabling many different styles of testing.

Unlike previous versions of JUnit, JUnit 5 is composed of several different modules from three different sub-projects.

**JUnit 5 = JUnit Platform + JUnit Jupiter + JUnit Vintage**

* **JUnit Platform** serves as a foundation for launching testing frameworks on the JVM.<br>
* **JUnit Jupiter** is the combination of the new programming model and extension model for writing tests and extensions in JUnit 5. The Jupiter sub-project provides a TestEngine for running Jupiter based tests on the platform.<br>
* **JUnit Vintage** provides a TestEngine for running JUnit 3 and JUnit 4 based tests on the platform.

## Implementation

```grovy
testImplementation 'org.junit.jupiter:junit-jupiter-api:5.7.2'
```
or
```grovy
testImplementation(platform('org.junit:junit-bom:5.7.2'))
testImplementation('org.junit.jupiter:junit-jupiter')
```
## Some useful info

Ctrl + Shift + T - for create new test for current class

## Annotations

### @Test
Denotes that a method is a test method
Методы для выполнения тестов, будут вызваны при запуске теста

### @BeforeEach
Denotes that the annotated method should be executed before **each** @Test, @RepeatedTest, @ParameterizedTest, or @TestFactory method in the current class

### @AfterEach
Denotes that the annotated method should be executed after **each** @Test, @RepeatedTest, @ParameterizedTest, or @TestFactory method in the current class

### @BeforeAll
Denotes that the annotated method should be executed before **all** @Test, @RepeatedTest, @ParameterizedTest, and @TestFactory methods in the current class

### @AfterAll
Denotes that the annotated method should be executed after **all** @Test, @RepeatedTest, @ParameterizedTest, and @TestFactory methods in the current class

### @DisplayName
Declares a custom display name for the test class or test method.

Отображаемое название теста<br>
Значение аннотации имеет приоритет перед названием функции<br>
Аннотация применима и к классу
```java
@DisplayName("Override class name")
class HelloJunit5Test {

    @DisplayName("\uD83D\uDC4D")
    @Test
    fun `First test ╯°□°）╯`() {
        print("Hello, JUnit5!")
    }
}
```


## Assertions
Assertion'ы находятся в классе org.junit.jupiter.Assertions и являются статическими методами.<br>








https://habr.com/ru/post/346452/
