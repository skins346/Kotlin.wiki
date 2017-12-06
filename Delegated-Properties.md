* **lazy properties**: the value gets computed only upon first access;
* **observable properties**: listeners get notified about changes to this property;
* **storing properties in a map**, instead of a separate field for each property.

```java
class Example {
    var p: String by Delegate()
}
```

```java
class Delegate {
    operator fun getValue(thisRef: Any?, property: KProperty<*>): String {
        return "$thisRef, thank you for delegating '${property.name}' to me!"
    }
 
    operator fun setValue(thisRef: Any?, property: KProperty<*>, value: String) {
        println("$value has been assigned to '${property.name} in $thisRef.'")
    }
}
```

```java
val e = Example()
println(e.p)
//Example@33a17727, thank you for delegating ‘p’ to me!

e.p = "NEW"
//NEW has been assigned to ‘p’ in Example@33a17727.

```

### Standard Delegates

**1. Lazy**
- 첫번째 get() 호출만 lambda 내용 실행 , 그 뒤 부터는 저장된 property만 반환
```java
val lazyValue: String by lazy {
    println("computed!")
    "Hello"
}

fun main(args: Array<String>) {
    println(lazyValue)
    println(lazyValue)
}

//computed!
//Hello
//Hello
```
- lazy()에 파라미터 여러 종류 있음(동기화와 관련된): 요건 따로 참고 
  - LazyThreadSafetyMode.PUBLICATION
  - LazyThreadSafetyMode.NONE

<br>**2. Observable**
- Delegates.observable(): 2개의 파라미터
```java
import kotlin.properties.Delegates

class User {
    var name: String by Delegates.observable("<no name>") {
        prop, old, new ->
        println("$old -> $new")
    }
}

fun main(args: Array<String>) {
    val user = User()
    user.name = "first"
    user.name = "second"
}

//<no name> -> first
//first -> second
```
* **참고**: Delegates.vetoable()를 쓰면 람다 안에 조건문 넣을 수 있음(reference에는 이걸 intercept한다고 표현)
```java
class User {
    var name: String by Delegates.observable("<no name>") {
        prop, old, new ->
        newValue > 10 
    }
}
```

### Storing Properties in a Map
```java
class User(val map: Map<String, Any?>) {
    val name: String by map
    val age: Int     by map
}

val user = User(mapOf(
    "name" to "John Doe",
    "age"  to 25
))

println(user.name) // Prints "John Doe"
println(user.age)  // Prints 25
```

```java
class MutableUser(val map: MutableMap<String, Any?>) {
    var name: String by map
    var age: Int     by map
}
```

### Local Delegated Properties(since 1.1) 
??

### Property Delegate Requirements
- fun앞에 operator 키워드 필요 
```java
interface ReadOnlyProperty<in R, out T> {
    operator fun getValue(thisRef: R, property: KProperty<*>): T
}

interface ReadWriteProperty<in R, T> {
    operator fun getValue(thisRef: R, property: KProperty<*>): T
    operator fun setValue(thisRef: R, property: KProperty<*>, value: T)
}
```

### Translation Rules
?

### Providing a delegate (since 1.1) 
?

