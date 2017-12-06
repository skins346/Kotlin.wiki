### Classes
```java
class Invoice {
}

class Empty
```
### Constructors
**Primary Constructor**: 주 생성자
```java
//생성자 표현법 3가지
//1.
class User constructor(_nickname: String) { //파라미터가 하나만 있는 주 생성자
    val nickname: String
    init { //초기화 블록
      nickname = _nickname
    }
}

//2. 주 생성자 앞에 별다른 어노테이션이나 가시성 변경자가 없다면 constructor 생략 가능
class User(_nickname: String) {
    val nickname = _nickname
}

//3. 
class User(val nickname: String) 
```
```java
//함수 파라미터와 마찬가지로 생성자 파라미터에도 디폴트 값 정의 가능
class User(val nickname: String, val isSubscirbed: Boolean = true) 

//주 생성자 안에서 프로퍼티 선언 가능
class Person(val firstName: String, val lastName: String, var age: Int) {
    // ...
}

//annotations or visibility modifiers가 존재하면 constructor 키워드 필요!
class Customer public @Inject constructor(name: String) { ... }
```

**Secondary Constructor**: 부 생성자
```java
class Person {
    constructor(parent: Person) {
        parent.children.add(this)
    }
}
```
```java
class Person(val name: String) {
    constructor(name: String, parent: Person) : this(name) {
        parent.children.add(this)
    }
}
```
```java
class Constructors {
    init {
        println("Init block")
    }

    constructor(i: Int) {
        println("Constructor")
    }
}
//Init block
//Constructor
```
```java
//기본적으로 생성자를 선언 안하면 자동으로 파라미터 없는 주 생성자 만든다. 
//하지만 생성자가 public이 아니길 원하면 해당 modifier를 붙여햐함 
class DontCreateMe private constructor () {
}
```
### Creating instances of classes
```java
val invoice = Invoice()

val customer = Customer("Joe Smith")
```
### Inheritance
- 코틀린 모든 클래스의 superclass는 **Any**
- Any와 java.lang.Object는 같지 않음(Any는 equals(), hasCode(), toString()만 멤버로 가짐
- 만약 java.lang.Object가 Any로 변환되려면 extension functions를 이용해서 나머지 멤버를 구현함
- Kotlin는 기본적으로 final임 (상속을 위해서 open 키워드를 써야함)
```java
open class Base(p: Int)

class Derived(p: Int) : Base(p)
```
```java
//만약에 주 생성자가 없다면 부생성자에서 super 키워드를 통해 상위 클래스의 생성자를 호출해줘야함 
class MyView : View {
    constructor(ctx: Context) : super(ctx)

    constructor(ctx: Context, attrs: AttributeSet) : super(ctx, attrs)
}
```
### Overriding Methods
```java
open class Base {
    open fun v() {}
    fun nv() {}
}
class Derived() : Base() {
    override fun v() {}
}
```
```java
//override된 메소드는 기본적으로 open임 -> 다시 overide되는 걸 막으려면 final 사용
open class AnotherDerived() : Base() {
    final override fun v() {}
}
```
### Overriding Properties
```java
//Each declared property can be overridden by a property with an initializer or by a property with a getter method.
open class Foo {
    open val x: Int get() { ... }
}

class Bar1 : Foo() {
    override val x: Int = ...
}
```
```java
//You can also override a val property with a var property, but not vice versa.(역으로 안됨) 
interface Foo {
    val count: Int
}

class Bar1(override val count: Int) : Foo //주 생성자 안에 override 키워드 사용 가능

class Bar2 : Foo {
    override var count: Int = 0
}
```
### Calling the superclass implementation
```java
//super 키워드를 통해 상위 클래스의 멤버 접근 가능
open class Foo {
    open fun f() { println("Foo.f()") }
    open val x: Int get() = 1
}

class Bar : Foo() {
    override fun f() { 
        super.f()
        println("Bar.f()") 
    }
    
    override val x: Int get() = super.x + 1
}
```
```java
//inner class에서 Outer class 멤버 접근하려면 super@Outer 키워드 사용
class Bar : Foo() {
    override fun f() { /* ... */ }
    override val x: Int get() = 0
    
    inner class Baz {
        fun g() {
            super@Bar.f() // Calls Foo's implementation of f()
            println(super@Bar.x) // Uses Foo's implementation of x's getter
        }
    }
}
```
### Overriding Rules
```java
open class A {
    open fun f() { print("A") }
    fun a() { print("a") }
}

interface B {
    fun f() { print("B") } // interface members are 'open' by default
    fun b() { print("b") }
}

class C() : A(), B {
    // The compiler requires f() to be overridden:
    override fun f() {
        super<A>.f() // call to A.f()
        super<B>.f() // call to B.f()
    }
}
```

