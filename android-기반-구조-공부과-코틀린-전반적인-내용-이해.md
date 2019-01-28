안드로이드 아키텍처 관련 사이트
https://developer.android.com/guide/platform/?hl=ko



안드로이드 : 리눅스 커널 기반



***


# 코틀린
코틀린 관련 학습 사이트
https://kotlinlang.org/docs/reference/basic-syntax.html




2017년 안드로이드에서 공식으로 채택된 언어이며, 

Consise, Safe, Interoperable, Tool-friendly 등의 장점이 있음

java와 100% 호환성을 보여줌

안드로이드 3.0 부터 코틀린을 지원







## 기본 문법

코틀린은 ; 을 사용하지 핞으며, 변수 타입이 뒤에 붙는 형태이다. (지정 할수도 하지 않는것도 가능)








### package 선언

소스파일 상단에 선언하면 된다.


`package hello.demo`
`import java.util.*`







### 함수 선언

다음과 같이 함수를 선언한다

```
fun sum(a:Int, b: Int):Int{
    return a+b;
}
```


다음과 같은 방법도 가능하다

`fun sum(a:Int, b:Int) = a+b`



이 방법 일때는 아래와 같이 main 문을 선언한다.


```
fun main(){
     println("sum result is ${sum(19,23)}")
}
```



만약 c++언어의 void와 같이 표현 하고 싶으면 

`fun sum(a:Int, b:Int):Unit { }` 

과 같이 표현한다. Unit은 생략해도 상관 없다.









### 변수 선언 - val, var

read-only이며, 지역 변수인 경우는 **val**이라는 keyword를 이용한다. // c++의 const와 같은 역할을 한다.

다음과 같이 변수를 선언한다.

```
val a : Int = 1

val b = 2 // Int 타입으로 유추한다

val c : Int // 초기화 값이 정해지지 않으면 type을 선언해야한다.

c = 3 // 지연할당 이라고 한다....
```


**var**은 재할당이 가능한 keyword이다

```
var x = 5 // Int 타입으로 유추된다.

x+1=x
```



상위 레벨의 변수는 다음과 같이 선언한다

```
var x = 0

fun testfun(){

   x += 1

}
```








### Comments

주석에 대해서는 다음과 같이 선언한다 
```
/*주석 여러줄을 표현 가능

합니다*/

// 주석 한줄만 표현 가능합니다.

```







### String templates

문자열인 경우에는 다음과 같이 사용합니다

```
var a = 1

val s1 = "a is $a" // $를 통하여 변수라는것을 표시


//변형

val s2 = "${s1.replace("is","was")}, but now is $a}" // s1의 문자열에서 is라는 단어를 was로 변경

                                                    // 함수를 ${}안에 넣으므로서 함수의 결과값을 string으로 변환 가능

```


