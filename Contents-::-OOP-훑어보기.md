# OOP가 뭐예요?

`객체 지향 프로그래밍(Object-Oriented Programming)`으로 프로그래밍의 설계 패러다임 중 하나이며, 현실 세계를 프로그램 설계에 반영한다는 개념을 기반으로 접근하는 방법이다.  
90년대 초반부터 유명해지기 시작했지만 아직까지도 전 세계의 많은 프로그래머들이 사용하고 있는 설계 패턴 중 하나이기 때문에 알아둬서 나쁠 건 없다.

>프로그램 설계방법론이자 개념의 일종.  
>프로그램을 단순히 데이터와 처리 방법으로 나누는 것이 아니라, 프로그램을 수많은 '객체'라는 기본 단위로 나누고 이 객체들의 상호작용으로 서술하는 방식이다. 객체란 하나의 역할을 수행하는 '메소드와 변수(데이터)'의 묶음으로 봐야 한다.  
> [객체 지향 프로그래밍 - 나무위키](https://namu.wiki/w/%EA%B0%9D%EC%B2%B4%20%EC%A7%80%ED%96%A5%20%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D)

# 객체 지향 프로그래밍을 왜 알아야 하나요?

최근 OOP의 단점을 이야기하며 함수형 프로그래밍과 같은 새로운 설계 패러다임이 각광받기도 했다. 사실 `객체 지향 프로그래밍`이냐 `함수형 프로그래밍`이냐 는 결국 `프로그램을 어떻게 설계할 것인가?`에 대한 선택 사항이다.  
따라서, 시대나 용도에 맞게 개선된 패러다임이 제시되는 것은 자연스러운 흐름이다.

어떤 패러다임을 선호 하는지는 개인의 자유이지만, 해당 기술의 장단점과 그 기술을 선택했을 때 얻을 수 있는 것과 잃을 수 있는 것을 제대로 파악하고 있어야 올바른 선택을 할 수 있기 때문에 함수형 프로그래밍을 선택한다고 하더라도 객체 지향 프로그래밍이 무엇인지 알고 있어야 하는 것은 마찬가지다.

# 객체 지향이라는 것은 무엇을 의미하나요?

Object-Oriented Programming을 한글로 번역한 것이다. 이를 분리해서 해석하면 Object= 객체, Oriented = ~ 지향하는 또는 (기능적으로) 방향 지어진, Programming = 프로그래밍과 같다. 이 의미들을 풀어서 다시 써보면 `객체를 목적으로 하는 프로그래밍 방법`이라고 할 수 있다.  
객체를 설명하기 위해서는 클래스라는 개념을 함께 설명해야하는데, 용어가 직관적이지 않아서 그렇지 조금만 생각해보면 누구나 다 이해할 수 있는 개념이다.

# 객체와 클래스, 인스턴스

* 객체(Object)란?  
  * 소프트웨어 세계에 구현할 대상

* 인스턴스(Instance) 란?  
  * 설계도를 바탕으로 소프트웨어 세계에 구현된 구체적인 실체 

* 클래스(Class) 란?  
  * 객체를 만들어 내기 위한 설계도

~~~java
public class Animal {
  ...
}

public class Main {
  public static void main(String[] args) {
    Animal cat, dog;

    cat = new Animal();
    dog = new Animal();
  }
}
~~~

# 추상화(Abstraciton)
공통의 속성이나 기능을 묶어 이름을 붙이는 것  
객체 지향적 관점에서 클래스를 정의하는 것을 바로 추상화라고 정의할 수 있다.
위 예제와 같이 고양이와 개가 있을 때 우리는 이것들을 각각의 객체라 하며 이 객체들을 하나로 묶으려 할 때,
동물 또는 생물이라는 어떤 추상적인 객체로 크게 정의한다고 하면, 이때 동물 또는 생물이라고 묶는 것을 추상화라고 한다.

# 캡슐화(Encapsulation)
캡슐화 : 클래스 필드는 관련 메소드와 함께 묶여 있다는 개념. 필드가 직접적으로 조작 되지 않도록 하는 것
> 데이터 구조와 데이터를 다루는 방법을 결함시켜 묶는 것.

은닉화 : 다른 컴포넌트(클래스, 인스턴스 등)로 부터 내가 가진 정보를 숨기는 것이다.
ex) private 접근자

캡슐화는 은닉화 - private 접근자를 사용하여 필드를 숨긴뒤, 메소드를 통해서만 해당 필드에 접근하도록 함으로써 달성 가능 

아래 예제는 완전한 캡슐화는 아니지만 캡슐화를 하는 방법에 대한 예제입니다.
캡슐화는 디자인 패턴을 다룰때 많이 사용되므로 그때 심도있게 다루도록 하겠습니다.

~~~java
//캡슐화 해보세요.
public class Animal {
    public String name;
}

//캡슐화 해봤어요.
public class Animal {
    private String name;

    public String setName(String name) {
        this.name = name;
    }
}

//고수의 느낌으로 캡슐화를 해봤어요.
public class Animal {
    private String type;

    public String setName(String name) {
        setName(name, "");
    }

    public String setName(String name, String type) {
        this.type = name + type;
    }
}
~~~

# 상속(Inheritance)
부모클래스의 속성과 기능을 그대로 이어받아 사용할 수 있게하고 기능의 일부분을 변경해야 할 경우 상속받은 자식클래스에서 해당 기능만 다시 수정(정의)하여 사용할 수 있게 하는 것이다.  
Java에서는 다중 상속을 허용하지 않고 단일 상속으로 하나의 책임을 가지되 Interface라는 것으로 여러 기능을 구현하고 확장할 수 있도록 하였다.  
C++에서는 Interface가 없고 그냥 class로 쓴다. virtual로 수습 - 여기서 Java가 C++보다 OOP 철학에 가깝다는 근거로 자주 언급된다.

~~~java
//Animal.java
public class Animal {
    public String name;
    public String behavior;

    public String getInfo() {
        return name + " , 좌우명: " + behavior;
    }
}

//Cat.java
public class Cat extends Animal {
    public Cat(){
        name = "고양이";
        behavior= "꼭대기를 올라가자!";
    }
}

//Dog.java
public class Dog extends Animal {
    public Dog(){
        name = "개";
        behavior= "꼬리를 흔들자!";
    }

    //SOLID 원칙 LSP(Liskov substitution principle) 위배
    @Override
    String getInfo() {
        return name + ", 사랑 받기 위한 행동: " + behavior;
  }
}

public class Main {
    public static void main(String[] args) {
        Cat cat = new Cat();
        cat.getInfo();

        Dog dog = new Dog();
        dog.getInfo();
  }
}
~~~

# 다형성(Polymorphism)
하나의 변수명, 함수명 등이 상황에 따라 다른 의미로 해석될 수 있는 것이다.
즉, 오버라이딩(Overriding), 오버로딩(Overloading)이 가능하다는 얘기다.
오버라이딩 : 부모클래스의 메서드와 같은 이름, 매개변수를 재정의 하는것.
오버로딩 : 같은 이름의 함수를 여러개 정의하고, 매개변수의 타입과 개수를 다르게 하여 매개변수에 따라 다르게 호출할 수 있게 하는 것. 

# 마치며..
객체지향 없이도 우리는 Java를 이용해서 문제를 해결할 수 있다. 객체지향에 대해 이해하기 어렵고 왜 해야 하는 지 이해하기 힘들다면 조급하게 알 필요는 없다. 코드가 복잡해지게 되면 객체지향의 필요성에 대해 공감하게 되고 그때 다시 공부하면 된다. 단, 그게 지금이면 정말 좋다.

### 추가로 공부해볼만 한 것들
Interface  
Package  
Getter, Setter  
Solid