# val, var?, 함수선언
## val
Scalar에서 val은 C의 `const`, Java의 `final` 과 같은 역활을 한다. 즉 상수 선언을 위해 필요한 Keyword이다.
이에 아래와 같이 이미 값이 할당된 상수에 다른 값을 할당하면 에러가 발생한다.
~~~~~~
 scala> val num = 90
 num: Int = 90
 scala> num = 88
 <console>:12: error: reassignment to val
       num = 88
           ^
~~~~~~
## var
Scala에서 var는 val과는 달리 값을 재할당 할 수 있는 변수를 선언하기 위해 사용된다.
~~~~~~
scala> var num = 90
num: Int = 90
scala> num = 80
num: Int = 80
~~~~~~
## 함수선언
Scala의 함수 선언은 Java, C 등에 익숙해져 있는 이들이라면 생소할 수 있다.
~~~~~~
def func(v: Int):Int = v + 1
~~~~~~
여기에서 def 는 함수선언을 위한 keyword 이며 
