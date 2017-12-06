### Data class
- 값을 저장하는 것이 주된 기능인 클래스 
```java 
data class User(val name: String, val age: Int) 
```
- 컴파일러는 주 생성자에 정의되어 있는 모든 프로퍼티에서 다음 멤버들을 자동적으로 만든다. 
  - **equals()** / **hashCode()** pair
  - **toString()** of the form "User(name=John, age=42)"
  - **componentN() functions** corresponding to the properties in their order of declaration;
  - **copy()** function (see below).<br><br>
- 다음 4가지 조건을 만족해야함
  - 주 생성자는 적어도 하나의 파라미터를 가지고 있어야함
  - 모든 주 생성자의 파라미터는 **val** or **var**로 되어야함
  - Data 클래스는 **abstract**, **open**, **sealed** or **inner** 일 수 없음
  - (코틀린 1.1 이전)에는 Data 클래스는 인터페이스만 구현할 수 있음<br><br>
- 추가적인 규칙 
  - equals(), hashCode() or toString()가 구현되어 있거나 상위 클래스에 final로 구현되어 있으면 이 함수들은 생성이 안되고 원래 있던걸 사용 
  - ?  
  - copy()클래스를 상속받는것은 kotlin 1.2에서 deprecated 됬고, 1.3에서 금지 될 꺼임
  - componentN()와 copy()의 명시적 구현은 허용이 안됨

### Copying
```java
fun copy(name: String = this.name, age: Int = this.age) = User(name, age) 

val jack = User(name = "Jack", age = 1)
val olderJack = jack.copy(age = 2)
```

### Data Classes and Destructuring Declarations
```java
//Data 클래스의 Component function은 destrucutring declarations를 가능하게 함
val jane = User("Jane", 35) 
val (name, age) = jane
println("$name, $age years of age") // prints "Jane, 35 years of age"
```

### Standard Data Classes
Pair와 Tripe: data클래스를 라이브러리화 함