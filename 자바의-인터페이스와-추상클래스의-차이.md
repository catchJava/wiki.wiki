# 추상 클래스(abstract class)가 뭐예요?
추상클래스(abstract)는 일반 클래스보다 조금더 추상적은 개념의 것을 정의한다.  
추상클래스(abstract)의 추상 메서드와 그냥 메서드, 멤버필드, 생성자를 정의 할 수 있지만, 추상메서드는 내용을 정의 할 수 없다.  
추상클래스(abstract)의 추상 메서드를 정의하면 추상 클래스를 상속받은 클래스에서는 반드시 추상 메서드를 Override 하여 정의하여야 한다.  
추상클래스(abstract)는 abstract class [클래스명] 으로 정의한다.  
추상클래스(abstract)의 추상메서드는 [접근제한자] abstract [return 자료형] [메서드이름] 으로 정의한다.  
추상클래스(abstract)는 extends 로 상속받는다.  
추상클래스(abstract)는 다중 상속이 안된다.  

~~~java
// 추상 클래스 구현
abstract class Animal {
    String animal_name;

    Animal(String name) {
        animal_name = name;
    }

    public abstract void cry();
    public abstract void behavior();
}

class Tiger extends Animal {
    public Tiger(String name) {
        super(name);
    }

    @Override
    public void cry() {
        System.out.println("어흥!");
    }

    @Override
    public void behavior() {
        System.out.println("물어버린다!");
    }
}

class Dog extends Animal {
    public Dog(String name) {
        super(name);
    }

    @Override public void cry() {
        System.out.println("멍멍!");
    }

    @Override public void behavior() {
        System.out.println("꼬리 트위스트~");
    }
}

public class Abstract {
    public static void main(String [] ar){
        Tiger tiger = new Tiger("고랑이");
        tiger.cry();
        tiger.behavior();
        System.out.println("사자의 이름은 :" + tiger.animal_name);
        Dog dog = new Dog("개");
        dog.cry();
        dog.behavior();
        System.out.println("개의 이름은 :" + dog.animal_name);
    }
}
~~~

예제를 보면 Animal 이라는 추상 클래스를 정의해보았다.Tiger클래스나 Dog 클래스가 특정 동물을 지칭하며 구체적인것에 비해 Animal 추상클래스는 동물이라는 조금더 추상적인 개념으로 쓰였다. 예제와 같이 추상클래스 안에 cry() 나 behavior() 같은 추상 메서드를 정의 하였는데 추상 클래스를 상속받은 Tiger 나 Dog 클래스는 반드시 이 추상 메서드를 Override 해야 한다.

~~~java
class Tiger extends Animal {
    
    public Tiger(String name) {
        super(name);
    }
 
    @Override
    public void cry() {
        System.out.println("어흥");
    }
 
    @Override
    public void behavior() {
        System.out.println("물어버린다!");
    }
}
~~~

Tiger 클래스만 살펴 보자면, cry 메서드와 behavior 메서드를 Override 하고 여기서 재정의 하였다. 조금 특이한것이 있다면 생성자에 인자로 String name 을 받고 이것을 super(name)을 통하여 상위 클래스의 생성자로 보낸다. 이렇게 사용하면 추상클래스에서 정의했던 생성자를 이용하게되고 추상클래스의 멤버필드인 animal_name 에 String name 을 등록 할 수 있다. 

~~~java
    Tiger tiger = new Tiger("Hodol");
    System.out.println("사자의 이름은 :" + tiger.animal_name);
~~~

이것은 추상클래스만의 성격은 아니다. 일반 클래스를 상속받아서 같은 방법으로 사용하여도 같은 결과를 가진다. 이것을 보여드린 이유는 이어서 설명할 인터페이스(Interface)와 추상클래스(abstract) 의 차이를 설명하기 위함이니 잘 기억하길 바란다.

# 인터페이스가 뭐예요?
인터페이스(interface)는 추상클래스보다 훨씬 극단적이고 제한적인 성격을 가지고 있다.  
인터페이스(interface)는 멤버필드와 추상메서드만 정의 할 수 있다.  
인터페이스(interface)를 상속받을려면 extends를 사용하면 안되고 implements 를 사용해야 한다.  
인터페이스(interface)는 다중상속이 가능하다.  
인터페이스(interface)의 추상메서드는 일반클래스의 메서드 형식과 같지만 몸통을 가질 수 없다.  
인터페이스(interface)의 선언은 interface [이름]으로 한다. 
 
~~~java
public class ExamInterface {
    public static void main(String[] ar) {
        Door door = new Door();
        door.open();
        door.close();
        door.Red();
        door.Blue();
        Bottle bottle = new Bottle();
        bottle.open();
        bottle.close();
    }
}

interface OpenCloseIf {
    public void open();
    public void close();
}

interface PaintIf {
    public void Red();
    public void Blue();
}

class Door implements OpenCloseIf , PaintIf {
    @Override
    public void open() {
        System.out.println("Door Open"); 
    }

    @Override
    public void close() {
        System.out.println("Door Close");
    }

    @Override
    public void Red() {
        System.out.println("Paint the door red");
    }

    @Override
    public void Blue() {
        System.out.println("Paint the door blue");
    }
}

class Bottle implements OpenCloseIf {
    @Override
    public void open() {
        System.out.println("Bottle Open");
    }
    @Override
    public void close() {
        System.out.println("Bottle Close");
    }
}
~~~

추상클래스(abstract)에서 말한 생성자를 기억해보자. 여기서 인터페이스와 큰 차이점은 abstract는 조금더 class 의 성격을 가지고 있고 interface는 그와 다르게 메서드나 멤버 변수만을 정의하여 다른 클래스에서 그것을 사용하도록 강제하는 역할에만 충실하다. 또 다른 점은 인터페이스는 implements라는 키워드로 상속을 받기 때문에 여러개의 인터페이스를 하나의 클래스에서 같이 사용하는 다중 상속이 가능하지만 abstract는 클래스의 성격이 강하기때문에 extends로 상속하여 하나의 클래스에서 하나의 abstract만을 상속 할 수 있다.