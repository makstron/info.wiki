# Atomic

```java
var i = AtomicInteger()
 
val job1 = launch(Dispatchers.Default) {
   repeat(100000) {
           i.incrementAndGet()
   }
}
 
val job2 = launch(Dispatchers.Default) {
   repeat(100000) {
           i.incrementAndGet()
   }
}
 
job1.join()
job2.join()
```

# synchronized

```java
val job1 = launch(Dispatchers.Default) {
   repeat(100000) {
           increment()
   }
}
 
val job2 = launch(Dispatchers.Default) {
   repeat(100000) {
       increment()
   }
}
 
job1.join()
job2.join()

//////

var i = 0
 
@Synchronized
fun increment() {
   i++
}

```


# Lock