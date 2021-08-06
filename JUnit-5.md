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

### @Disabled

Used to disable a test class or test method; analogous to JUnit 4’s @Ignore. Such annotations are not inherited.

```java
@Disabled("Disabled until bug #2019 has been fixed!")
public class DisabledClassTest {

    @Disabled("Disabled until CustomerService is up!")
    @Test
    void testCustomerServiceGet() {
        assertEquals(2, 1 + 1);
    }

}
```

### @RepeatedTest
Число повторений теста
```java
@RepeatedTest(10, name = "{displayName} {currentRepetition} из {totalRepetitions}")
fun `Повторяемый тест`() {

}
```


## Assertions
Assertion'ы находятся в классе org.junit.jupiter.Assertions и являются статическими методами.<br>

### Базовые assertion'ы

```java
@Test
fun `Base assertions`() {
    assertEquals("a", "a")
    assertEquals(2, 1 + 1, "Optional message") // последним аргументом является сообщение, выводимое в случае ошибки
    assertEquals(2, 1 + 1, { "Assertion message " + "can be lazily evaluated" }) //лямбда-выражение вычисляется только в случае неудачного прохождения теста
    assertTrue(b)
    assertEquals(1.32, 2.05 - 0.73, 0.0001) // для дробных чисел позволяет указать дельту
    assertArrayEquals({1,2,3}, {1,2,3}) // Сравнивает массивы различных типов
    assertNull(null); // passed
    assertNotNull(null); // failed
    assertSame(obj, obj2); // use equals()
    assertNotSame(obj, obj2); // use equals()
    
    fail(); // Метод, который без всякой проверки просто завершит ваш тест неудачей
}
```

### Групповые assertion'ы

```java
class Person(val firstName: String, val lastName: String)
```
```java
import org.junit.jupiter.api.Assertions.assertAll
import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.function.Executable

class HelloJunit5Test {

    @Test
    fun `Grouped assertions`() {
        val person = Person("John", "Doe")
        assertAll("person",
                Executable { assertEquals("John", person.firstName) },
                Executable { assertEquals("Doe", person.lastName) }
        )
    }
}
```

### Проверка времени выполнения тестов

```java
@Test
fun `Timeout not exceeded`() {
    // Тест упадёт после выполнения лямбда-выражения, если оно превысит 1000 мс
    // Лямбда-выражение выполняется полностью, даже когда время выполнения уже превысило допустимое
    assertTimeout(ofMillis(1000)) {
        print("Выполняется операция, которая займёт не больше 1 секунды")
        Thread.sleep(3)
    }
}
```
```java
@Test
fun `Timeout not exceeded with preemptively exit`() {
    // Тест упадёт, как только время выполнения превысит 1000 мс
    assertTimeoutPreemptively(ofMillis(1000)) {
        print("Выполняется операция, которая займёт не больше 1 секунды")
        Thread.sleep(3)
    }
}
```

## Assumptions

Assumption'ы предоставляют возможность выполнения тестов только в случае выполнения определённых условий<br>
Предположения позволяют указать условия, при которых должен выполняться тест-кейс. Если эти условия выполнения теста не соблюдаются, тест автоматически считается успешным.

Assumptions class provides following overloaded methods.
1. Assumptions.assumeTrue() –  If the  condition is true, then run the test, else aborting the test.
2. Assumptions.false() –  If the  condition is false, then run the test, else aborting the test.
3. Assumptions.assumingThat() –   is much more flexible, If condition is true then executes, else do not abort test continue rest of code in test.

```java
@Test
public void testEJB()
{
    assumeTrue(System.getProperty("java.version").startsWith("1.8"))
    // test something here
}
```








<br><br><br>
[JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/)<br>
[Тестирование с помощью JUnit 5 на Kotlin](https://habr.com/ru/post/346452/)<br>
[10 интересных нововведений в JUnit 5](https://habr.com/ru/post/337700/)<br>
