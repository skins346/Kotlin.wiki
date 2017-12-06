```java
interface MyInterface {
    fun bar()
    fun foo() {
      // optional body
    }
}
```
### Implementing Interfaces
```java
class Child : MyInterface {
    override fun bar() {
        // body
    }
}
```
### Properties in Interfaces
```java
//인터페이스의 프로퍼티는 backing field를 가질 수 없어서 accessor에서 프로퍼티 참조 못함
interface MyInterface {
    val prop: Int // abstract

    val propertyWithImplementation: String
        get() = "foo"

    fun foo() {
        print(prop)
    }
}

class Child : MyInterface {
    override val prop: Int = 29
}
```

### Resolving overriding conflicts
```java
interface A {
    fun foo() { print("A") }
    fun bar()
}

interface B {
    fun foo() { print("B") }
    fun bar() { print("bar") }
}

class C : A {
    override fun bar() { print("bar") }
}

class D : A, B {
    override fun foo() {
        super<A>.foo()
        super<B>.foo()
    }

    override fun bar() {
        super<B>.bar()
    }
}
```