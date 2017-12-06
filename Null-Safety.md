### Nullable types and Non-Null Types
```java
var a: String = "abc"
a = null // compilation error

var b: String? = "abc"
b = null // ok

val l = a.length //safe
val l = b.length // error: variable 'b' can be null
```

### Checking for null in conditions
?

### Safe Calls 
**?.**
```java
foo?.bar() 
// foo != null -> foo.bar()
// foo == null -> null
```

### Elvis Operator 
**?:**
```java
foo ?: bar

//foo != null -> foo
//foo == null -> bar
```

```java
//?: 우항에 throw, return 올 수 있음
fun foo(node: Node): String? {
    val parent = node.getParent() ?: return null
    val name = node.getName() ?: throw IllegalArgumentException("name expected")
    // ...
}
```

### The !! Operator
```java
foo!!
//foo != null -> foo
//foo == null -> NullPointerException
```

### Safe Casts
```java
foo as? Type 
//foo is Type -> foo as Type
//foo !is Type -> null 
```

### Collections of Nullable Type
- **filterNotNull()**: 컬렉선 원소중 null 인거 걸러냄
```java
val nullableList: List<Int?> = listOf(1, 2, null, 4)
val intList: List<Int> = nullableList.filterNotNull()
```