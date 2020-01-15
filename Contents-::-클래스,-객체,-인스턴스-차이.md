### 클래스(Class), Object(객체), Instance(인스턴스)

### 클래스(Class) 란
* 개념
     * 클래스(class)는 객체 지향 프로그래밍(OOP)에서 특정 객체를 생성하기 위해 변수와 메소드를 정의하는 일종의 틀
     * 객체를 정의 하기 위한 상태(멤버변수)와 메서드(함수)로 구성
* 특징
     * 클래스는 전부 혹은 일부를 그 클래스 특성으로부터 상속받는 서브클래스를 가질 수 있으며, 클래스는 각 서브클래스에 대해 수퍼클래스가 된다.
     * 서브클래스는 자신만의 메소드와 변수를 정의할 수도 있다.
     * 이러한 클래스와 그 서브클래스 간의 구조를 "클래스 계층(hierarchy)"이라 한다.

### 객체(Object) 란
* 개념
     * 소프트웨어 세계에 구현할 대상
     * 클래스에 선언된 모양 그대로 생성된 실체
     * 객체는 클래스로 규정된 인스턴스로서, 변수 대신 실제값을 가진다.
* 특징
     * ‘클래스의 인스턴스(instance)’ 라고도 부른다.
     * 객체는 모든 인스턴스를 대표하는 포괄적인 의미를 갖는다.
     * oop의 관점에서 클래스의 타입으로 선언되었을 때 ‘객체’라고 부른다.

### 인스턴스(Instance) 란
* 개념
     * 설계도를 바탕으로 소프트웨어 세계에 구현된 구체적인 실체
     * 즉, 객체를 소프트웨어에 실체화 하면 그것을 ‘인스턴스’라고 부른다.
     * 실체화된 인스턴스는 메모리에 할당된다.(new)
* 특징
     * oop의 관점에서 객체가 메모리에 할당되어 실제 사용될 때 ‘인스턴스’라고 부른다.
     * 추상적인 개념(또는 명세)과 구체적인 객체 사이의 관계 에 초점을 맞출 경우에 사용한다.
          * ‘~의 인스턴스’ 의 형태로 사용된다.
          * 객체는 클래스의 인스턴스다.
          * 객체 간의 링크는 클래스 간의 연관 관계의 인스턴스다.
          * 실행 프로세스는 프로그램의 인스턴스다.
          * 즉, 인스턴스라는 용어는 반드시 클래스와 객체 사이의 관계로 한정지어서 사용할 필요는 없다.
     * 인스턴스는 어떤 원본(추상적인 개념)으로부터 ‘생성된 복제본’을 의미한다.

재미로 볼만한 글 : [바로가기](https://www.joinc.co.kr/w/Site/SoftWare_engineering/OOP)

***
~~~java
/* 클래스 */
public class Animal {
  ...
}
/* 객체와 인스턴스 */
public class Main {
  public static void main(String[] args) {
    Animal cat, dog; // '객체'

    // 인스턴스화
    cat = new Animal(); // cat은 Animal 클래스의 '인스턴스'(객체를 메모리에 할당)
    dog = new Animal(); // dog은 Animal 클래스의 '인스턴스'(객체를 메모리에 할당)
  }
}
https://gmlwjd9405.github.io/2018/09/17/class-object-instance.html
~~~
![간단메모리구조](http://postfiles1.naver.net/20101009_192/force44_1286554651150_01L04O_png/100810_1617_56JVM5.png?type=w2)


***

### 클래스, 객체, 인스턴스의 차이
* 클래스(Class) VS 객체(Object)
     * 클래스는 ‘설계도’, 객체는 ‘설계도로 구현한 모든 대상’을 의미한다.

* 객체(Object) VS 인스턴스(Instance)
     * 클래스의 타입으로 선언되었을 때 객체라고 부르고, 그 객체가 메모리에 할당되어 실제 사용될 때 인스턴스라고 부른다.
     * 객체는 현실 세계에 가깝고, 인스턴스는 소프트웨어 세계에 가깝다.
     * 객체는 ‘실체’, 인스턴스는 ‘관계’에 초점을 맞춘다.
     * 객체를 ‘클래스의 인스턴스’라고도 부른다.
     * ‘방금 인스턴스화하여 레퍼런스를 할당한’ 객체를 인스턴스라고 말하지만, 이는 원본(추상적인 개념)으로부터 생성되었다는 것에 의미를 부여하는 것일 뿐 엄격하게 객체와 인스턴스를 나누긴 어렵다.



### 참고
* 추상화 기법
     * 분류(Classification)
          * 객체 -> 클래스
          * 실재하는 객체들을 공통적인 속성을 공유하는 범부 또는 추상적인 개념으로 묶는 것
     * 인스턴스화(Instantiation)
          * 클래스 -> 인스턴스
          * 분류의 반대 개념. 범주나 개념으로부터 실재하는 객체를 만드는 과정
          * 구체적으로 클래스 내의 객체에 대해 특정한 변형을 정의하고, 이름을 붙인 다음, 그것을 물리적인 어떤 장소에 위치시키는 등의 작업을 통해 인스턴스를 만드는 것을 말한다.
          * ‘예시(Exemplification)’라고도 부른다.


~~~java
package org.opentutorials.javatutorials.object;
 
public class CalculatorDemo {
 
    public static void main(String[] args) {
        // 입에 담을 수 없는 매우 어려운 로직
        System.out.println(10 + 20);
        System.out.println(20 + 40);
    }
 
}
~~~

* 해당 부분에서 중복으로 사용되고 있는 "더하기" 라는 기능을 하나의 메소드로 만들어서 새롭게 구현

~~~java
package org.opentutorials.javatutorials.object;
 
public class CalculatorDemo2 {
 
    public static void sum(int left, int right) {
        System.out.println(left + right);
    }
 
    public static void main(String[] args) {
        sum(10, 20);
        sum(20, 40);
    }
 
}
~~~

* 여기에 "나누기" 와 같은 다른 기능이 추가된다면?

~~~java
package org.opentutorials.javatutorials.object;
 
public class ClaculatorDemo3 {
 
    public static void avg(int left, int right) {
        System.out.println((left + right) / 2);
    }
 
    public static void sum(int left, int right) {
        System.out.println(left + right);
    }
 
    public static void main(String[] args) {
        int left, right;
 
        left = 10;
        right = 20;
 
        sum(left, right);
        avg(left, right);
 
        left = 20;
        right = 40;
 
        sum(left, right);
        avg(left, right);
    }
 
}
~~~

### 위의 코드를 class로 변경 해본다면?
* 분류화 작업을 통해 공통된 클래스를 만들수 있다.
![분류화](https://s3.ap-northeast-2.amazonaws.com/opentutorials-user-file/module/516/1863.gif) 

* 메소드 sum과 avg는 변수 left와 right와 서로 연관 되어 있다. 
* 또한 합계와 평균을 구하는 작업은 다른 에플리케이션에서도 사용할 수 있는 기능.
* 이것들을 그룹핑해서 하나의 부품으로 만들면 필요할 때마다 반복적으로 사용할 수 있을 것이다. 

~~~java
class Calculator{
    int left, right;
      
    public void setOprands(int left, int right){
        this.left = left;
        this.right = right;
    }
      
    public void sum(){
        System.out.println(this.left+this.right);
    }
      
    public void avg(){
        System.out.println((this.left+this.right)/2);
    }
}

public class CalculatorDemo4 {
      
    public static void main(String[] args) {
          
        Calculator c1 = new Calculator();
        c1.setOprands(10, 20);
        c1.sum();       
        c1.avg();       
          
        Calculator c2 = new Calculator();
        c2.setOprands(20, 40);
        c2.sum();       
        c2.avg();
    }
  
}
~~~

출처 : https://gmlwjd9405.github.io/2018/09/17/class-object-instance.html