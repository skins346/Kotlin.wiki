클래스 계층 정의 시 계층 확장 제한<br> 
```java
sealed class Expr { //sealed로 표시된 클래스는 자동으로 open
    class Num(val value: Int) : Expr() // 하위 클래스는 모두 중첩으로 놓아야 함
    class Sum(val left: Expr, val right: Expr) : Expr()
}

fun eval(e: Expr): Int = 
    when (e) {  // 모든 하위 클래스 검사하므로 별도의 else 분기 없어도 됨.(중첩 클래스 말고 다른데서 상속 못함) 
      is Expr.Num -> e.value 
      is Expr.Sum -> eval(e.right) + eval(e.left)
    }
```
* sealed로 표시된 클래스는 자동으로 open
* 내부적으로 Expr 클래스는 private 생성자를 가진다. 
* sealed 인터페이스를 정의 할 수 없음 -> sealed 인터페이스가 있다면 그걸 자바에서 구현하는 것을 막을 수가 없음.(final interface 안되니까) 
* 코틀린 1.1 부터는 sealed 클래스 완화됨: 아무데서나(중첩x) 하위 클래스 정의 가능, 데이터 클래스로 하위클래스 정의 가능