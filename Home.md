# Scala-Study
## val, var?
### val
Scalar에서 val은 C의 `const`, Java의 `final` 과 같은 역활을 한다. 즉 상수 선언을 위해 필요한 Keyword이다.
이에 아래와 같이 이미 값이 할당된 상수에 다른 값을 할당하면 에러가 발생한다.

`scala> num = 88
<console>:12: error: reassignment to val
       num = 88
           ^`
