### Declaring Properties
* val: 변경 불가능(immutable) -> 초기화 하면 재대입 불가능(Java의 final)
* var: 변경 가능(mutable) -> Java의 일반 변수
```java
class Address {
    var name: String = ...
    var street: String = ...
    var city: String = ...
    var state: String? = ...
    var zip: String = ...
}

fun copyAddress(address: Address): Address {
    val result = Address() // there's no 'new' keyword in Kotlin
    result.name = address.name // accessors are called
    result.street = address.street
    // ...
    return result
}
```
----
### Getters and Setters
```java
var stringRepresentation: String
    get() = this.toString()
    set(value) { //value말고 다른 이름 쓸 수 있음
        setDataFromString(value) // parses the string and assigns values to other properties
    }
```
----
### Backing Fields
- 코틀린 클래스는 field를 가질 수 없음
- 'field'라는 식별자를 통해 접근할 수 있는, automatic backing field를 제공함
- field는 프로퍼티의 accessor에서만 사용 가능함
```java
var counter = 0 
  set(value) {
    if (value >= 0) field = value
  }
```
----

### Backing Fields 생성 조건
- accessor중 1개라도 기본 구현을 사용하는 경우
- custom accessor에서 field 식별자를 참조하는 경우
```java
var counter = 0
   set(value) {
      if (value >= 0) field = value
   }
```
- 아래의 경우는 backing field를 생성하지 않음
```java
val isEmpty: Boolean 
    get() = this.size == 0
```
----

### Backing Properties
- "implicit backing field" 방식이 맞지 않는 경우에는 
- "backing property"를 이용할 수도 있음
```java
private var _table: Map<String, Int>? = null
public val table: Map<String, Int>
    get() {
        if (_table == null) {
            _table = HashMap() // Type parameters are inferred
        }
        return _table ?: throw AssertionError("Set to null by another thread")
    }
```
----

### Compile-Time Constants
- 4가지 조건 
  - Top-level이거나 object 멤버여야함
  - String 이나 primitive type으로 초기화 되어야 함
  - custom getter가 없어야함 
```java
const val SUBSYSTEM_DEPRECATED: String = "This subsystem is deprecated"

@Deprecated(SUBSYSTEM_DEPRECATED) fun foo() { ... }
```

### Late-Initialized Properties and Variables
```java
public class MyTest {
    lateinit var subject: TestSubject

    @SetUp fun setup() {
        subject = TestSubject()
    }

    @Test fun test() {
        subject.method()  // dereference directly
    }
}
```

### Checking whether a lateinit var is initialized (since 1.2)
- **.isInitialized**: **lateinit va**r가 초기화 됬는지 체크
```java
if (foo::bar.isInitialized) {
    println(foo.bar)
}
```