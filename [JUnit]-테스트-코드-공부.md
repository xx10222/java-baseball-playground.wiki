## assertThatThrownBy
Exception이 발생하는 케이스를 테스트할 때 사용한다.  

<br>

> 예제 코드
```java
@Test
@DisplayName("입력값 범위 밖일 경우 StringIndexOutOfBoundsException 발생 여부 테스트")
void charAt() {
    String str = "abc";
    assertThatThrownBy(() -> str.charAt(str.length()))
            .isInstanceOf(StringIndexOutOfBoundsException.class)
            .hasMessageContaining("String index out of range")
            .hasMessageContaining(String.valueOf(str.length()));
}          
```
- 파라미터 : Exception이 발생하는 메서드를 람다식으로 입력한다
- inInstanceOf : 예상되는 Exception을 `.class` 형태로 입력한다
- hasMessageContaining : Exception 메시지에 입력되는 문자열이 포함되는지 확인한다