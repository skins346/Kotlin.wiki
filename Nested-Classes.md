기본적으로 중첩 클래스<br> 
클래스 B 안에 정의 된 클래스 A<br><br>
Java<br>
**중첩 클래스**(바깥쪽 클래스에 대한 참조를 저장하지 않음): static class A <br>
**내부 클래스**(바깥쪽 클래스에 대한 참조를 저장함): class A <br><br>
Kotlin<br> 
**중첩 클래스**(바깥쪽 클래스에 대한 참조를 저장하지 않음): class A <br>
**내부 클래스**(바깥쪽 클래스에 대한 참조를 저장함): inner class A <br><br>

```java
class Outer {
    inner class Inner {
      fun getOuterReference(): Outer = this@Outer
    }
}
```