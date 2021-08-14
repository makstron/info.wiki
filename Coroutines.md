### Essentially, coroutines are light-weight threads.

Include in project
```gradle
repositories {
    mavenCentral()
}
```
```gradle
dependencies {
    ...
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-core:1.4.2'
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.4.2'
}
```

suspend функцию
Job
Scope

### coroutineScope
Можно выделить два основных назначения coroutineScope:
1. создает свой scope, что позволяет ограничить распространение ошибки 
2. позволяет выносить вызов корутин в отдельные (suspend) функции

### supervisorScope
### withContext

#### NonCancellable
Job, который всегда active. Он может быть использован, если необходимо, чтобы код в withContext доработал до конца не обращая внимания на отмену родительской корутины.

```java
withContext(Dispatchers.IO + NonCancellable) {
      deleteTabImagePreview(tab)
      tabsDao.deleteTab(tab)
  }
```
### runBlocking

Запускает корутину, которая блокирует текущий поток, пока не завершит свою работу (и пока не дождется завершения дочерних корутин).<br>
В Android разработке такая корутина нужна для написания unit тестов, чтобы удержать поток, в котором выполняется тест. Иначе тест просто не дождется завершения выполнения вызываемых корутин и завершится. Подробнее об этом мы еще поговорим в уроке про тестирование.<br>
Если в runBlocking произойдет ошибка, то все его дочерние корутины поотменяются, а сам он выбросит исключение.<br>
Также он может вернуть результат своей работы.<br>
runBlocking не предполагается к использованию в основном коде Android приложения.<br>



# Channel

Канал используется, как средство передачи данных между корутинами. Т.е. он является ячейкой, куда одна корутина может поместить данные, а другая корутина - взять их оттуда.<br>
Канал - потокобезопасен

```java
val channel = Channel<Int>()

launch {
    // ...
    channel.send(5)
    // ...
}

launch {
    // ...
    val i = channel.receive()
    // ...
}
```

