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
fun parseInt(str: String): Int? {
    // ...
}
```
null 값이 가능하다면 nullable 로 명시하여야함

### Using type checks and automatic casts
```
if (obj is String) {
    // `obj` is automatically cast to `String` in this branch
    return obj.length
}
```
```
if (obj !is String) return null
```
```
if (obj is String && obj.length > 0) {
    return obj.length
}
```
is 연산자는 타입을 체크하고 자동 캐스트를 지원함

### Using a for loop
```
val items = listOf("apple", "banana", "kiwifruit")
for (item in items) {
    println(item)
}
```
```
for (index in items.indices) {
    println("item at $index is ${items[index]}")
}
```

### Using a while loop
```
var index = 0
while (index < items.size) {
    println("item at $index is ${items[index]}")
    index++
}
```

### Using when expression
```
fun describe(obj: Any): String =
when (obj) {
    1          -> "One"
    "Hello"    -> "Greeting"
    is Long    -> "Long"
    !is String -> "Not a string"
    else       -> "Unknown"
}
```

### Using ranges
```
val x = 10
val y = 9
if (x in 1..y+1) {
    println("fits in range")
}
```
in 연산자를 이용해 범위 안의 숫자인지 확인 가능

```
val list = listOf("a", "b", "c")

if (-1 !in 0..list.lastIndex) {
    println("-1 is out of range")
}
if (list.size !in list.indices) {
    println("list size is out of valid list indices range too")
}
```
범위 밖의 숫자인지 확인

```
for (x in 1..5) {
    print(x)
}
```
반복문에 범위 지정

```
for (x in 1..10 step 2) {
    print(x)
}
println()
for (x in 9 downTo 0 step 3) {
    print(x)
}
```
step 함수와 함께 건너뛰기, downTo 함수와 함께 순서 거꾸로 반복 가능

### Using collections
```
for (item in items) {
    println(item)
}
```
collection 배열과 함께 반복문

```
when {
    "orange" in items -> println("juicy")
    "apple" in items -> println("apple is fine too")
}
```
in 연산자로 collection item 체크 가능

```
fruits
.filter { it.startsWith("a") }
.sortedBy { it }
.map { it.toUpperCase() }
.forEach { println(it) }
```
람다(lambda) 표현식으로 collection item 을 filter, map 체크 가능

### Creating basic classes and their instances:
```
val rectangle = Rectangle(5.0, 2.0) //no 'new' keyword required
val triangle = Triangle(3.0, 4.0, 5.0)
```