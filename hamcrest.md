Hamcrest is the well-known framework used for unit testing in the Java ecosystem. It's bundled in JUnit and simply put, it uses existing predicates – called matcher classes – for making assertions.

Hamcrest is commonly used with junit and other testing frameworks for making assertions. Specifically, instead of using junit‘s numerous assert methods, we only use the API's single assertThat statement with appropriate matches.




## assertThat
Более читаемая форма.<br>
Принимает значение actual и прогоняет его через Matcher, чтобы убедиться, что это значение удовлетворяет условиям, заданным в мэтчере.
```java
import static org.hamcrest.CoreMatchers.*;
```

## Object мэтчеры

Мэтчеры для работы с объектами

* ### equalTo
Сравнивает, что два объекта равны (equals)
```java
assertThat(s1, equalTo(s2));
```

* ### assertEquals
```java
assertEquals(s1,s2);
```

* ### instanceOf
Выполняет проверку, что объект является инстанцией указанного класса.
```java
assertThat(s1, instanceOf(String.class));
```

* ### nullValue
Проверка на null
```java
assertThat(s1, nullValue());
```

* ### is
Мэтчер is, это так называемый “синтаксический сахар”. Не несет никакого смысла, предназначен только для повышения читабельности теста.
```java
assertThat(a, equalTo(b)); 
assertThat(a, is(equalTo(b))); 
```

* ### notNullValue
Проверка на не null
```java
assertThat(s1, notNullValue());
```

* ### sameInstance
Проверка, что значения являются одним и тем же объектом
```java
String s1 = new String("1");
String s2 = new String("1");
assertThat(s1, sameInstance(s2));
```


## Text мэтчеры
Мэтчеры для работы со строками

* ### startsWith
```java
```
* ### endsWith
```java
```
* ### containsString
```java
```


## Collections
Мэтчеры для работы с коллекциями

* ### hasItem
```java
```
* ### everyItem
```java
```


## Logical
Мэтчеры, позволяющие создавать логические блоки (И, ИЛИ, НЕ) из нескольких мэтчеров.

* ### allOf
```java
```
* ### both
```java
```
* ### anyOf
```java
```
* ### either
```java
```
* ### Not
```java
```


## Custom






[Some tutorial](https://www.baeldung.com/java-junit-hamcrest-guide)