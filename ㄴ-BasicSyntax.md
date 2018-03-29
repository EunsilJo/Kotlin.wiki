### Defining packages
```
package my.demo
import java.util.*
```

### Defining functions
```
fun sum(a: Int, b: Int): Int {
    return a + b
}
```
두개의 Int형 파라미터, Int형 반환 값을 가진 함수

```
fun sum(a: Int, b: Int) = a + b
```
두개의 Int형 파라미터, 함수 본문과 반환 타입을 유추할 수 있는 함수

```
fun printSum(a: Int, b: Int): Unit {
    println("sum of $a and $b is ${a + b}")
}
```
의미 없는 반환 값을 가진 함수

```
fun printSum(a: Int, b: Int) {
    println("sum of $a and $b is ${a + b}")
}
```
Unit 유형은 생략 가능

### Defining variables
```
val a: Int = 1  // Int형, 초기 값 선언
val b = 2   // Int형 유추, 초기 값 선언
val c: Int  // Int형, 초기 값 선언 안됨
c = 3       // 초기 값 선언
```
로컬 변수

```
var x = 5 // Int형 유추, 초기 값 선언
x += 1 // x = x + 1, x는 6
```
가변 변수

```
val PI = 3.14
var x = 0

fun incrementX() { 
    x += 1 //x = x + 1, x는 1, PI는 3.14
}
```
최상위 변수

### Comments
```
// This is an end-of-line comment

/* This is a block comment
   on multiple lines. */
```
라인, 블록 주석 작성 가능

### Using string templates
```
var a = 1
// simple name in template:
val s1 = "a is $a" //a is 1

a = 2
// arbitrary expression in template:
val s2 = "${s1.replace("is", "was")}, but now is $a" //a was 1, but not is 2
```

### Using conditional expressions
```
fun maxOf(a: Int, b: Int): Int {
    if (a > b) {
        return a
    } else {
        return b
    }
}
```
if-else 조건문 사용

```
fun maxOf(a: Int, b: Int) = if (a > b) a else b
```
expression 으로서 사용 가능, 함수 본문과 반환 타입을 유추할 수 있음

### Using nullable values and checking for null
```

```