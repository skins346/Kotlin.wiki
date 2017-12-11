Higher-order function: 파라미터로 function을 가지거나 function을 리턴하는 함수<br>
```java
fun <T> lock(lock: Lock, body: () -> T): T {
    lock.lock()
    try {
        return body()
    }
    finally {
        lock.unlock()
    }
}
```
----
### it: implicit name of a single parameter
```java
val doubled = ints.map { value -> value * 2 }
ints.map { it * 2 } //같은 표현
```

### Lambda Expression Syntax
```java
val sum = { x: Int, y: Int -> x + y }
val sum: (Int, Int) -> Int = { x, y -> x + y } //람다를 밖으로 빼서 쓸 수 있음
```
- 람다식에서 return을 명시하지 않으면 마지막 줄이 리턴됨
- return을 명시하려면 return@ 사용
```java
ints.filter {
    val shouldFilter = it > 0 
    shouldFilter
}

ints.filter {
    val shouldFilter = it > 0 
    return@filter shouldFilter
}
```