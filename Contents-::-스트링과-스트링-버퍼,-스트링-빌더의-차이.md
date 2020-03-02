# String, StringBuffer, StringBuilder

## 공통점
String (문자열)을 저장하고 관리하기 위한 **클래스**

## 차이점

### String
1. String은 '참조 자료형'이자 '불변클래스'이다.
* 참조 자료형?
* 참조 자료형이란 기본형(int, double, boolean, char etc..)을 제외한 모든 자료형으로 실제 데이터 값이 참조형 변수에 저장되는 것이 아닌 데이터의 주소값이 저장되는 형태
~~~java
// 아래 코드에서 몇 개의 객체가 생성될까

String name1 = new String("cat");  // 1 new 생성자 방식

String name2 = "cat"; // 2 리터럴 생성 방식

String name3 = "cat"; // 3 리터럴 생성 방식
~~~

* String 클래스는 자바에 내장된 클래스로 위와 같이 new 생성자로 새로운 객체를 생성할 수도 있고, " "안에 값을 입력하여 생성할 수도 있음.
* 다른 참조 자료형과의 가장 큰 차이점은 '불변' 하다는 특징을 가지고 있음, 즉 한번 객체가 생성돼서(JVM HEAP 영역) 저장된 값은 변하지 않음.
* 예를들어 아래의 경우 catcat이라는 새로운 객체를 만들고 name1는 catcat인스턴스를 참조하게 되며, 기존 데이터인 cat은 GC에 의해 소멸
~~~java
name1 = name1 + name1;
~~~
* 이렇듯 String 연산은 매번 새로운 인스턴스를 생성하기 때문에 메모리 관리 측면에서 매우 비효율적
* 이러한 이유로 만들어진 영역이 JVM heap 영역 내 String Constant Pool
* 이 영역에는 리터럴 방식으로 만들어진 문자열 값이 저장됨.

