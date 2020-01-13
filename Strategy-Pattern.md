스트래티지 패턴(Strategy Pattern)
1. 기본설명
    1. [정의](https://github.com/catchJava/wiki/wiki/Strategy-Pattern/_edit#%EC%A0%95%EC%9D%98)
    2. [역활](https://github.com/catchJava/wiki/wiki/Strategy-Pattern/_edit#%EA%B0%81%EA%B0%81%EC%9D%98-%EC%97%AD%ED%99%9C%EC%9D%B4-%EC%88%98%ED%96%89%ED%95%98%EB%8A%94-%EC%9E%91%EC%97%85)
    3. [참고](https://github.com/catchJava/wiki/wiki/Strategy-Pattern/_edit#%EA%B0%81%EA%B0%81%EC%9D%98-%EC%97%AD%ED%99%9C%EC%9D%B4-%EC%88%98%ED%96%89%ED%95%98%EB%8A%94-%EC%9E%91%EC%97%85)
    4. [문제점](https://github.com/catchJava/wiki/wiki/Strategy-Pattern#%EA%B0%84%EB%8B%A8%EC%98%88%EC%8B%9C)
    5. [해결책](https://github.com/catchJava/wiki/wiki/Strategy-Pattern#%ED%95%B4%EA%B2%B0%EB%B0%A9%EB%B2%95)



###  정의
* 행위를 클래스로 캡슐화해 동적으로 행위를 자유롭게 바꿀 수 있게 해주는 패턴
* 같은 문제를 해결하는 여러 알고리즘이 클래스별로 캡슐화되어 있고 이들이 필요할 때 교체할 수 있도록 함으로써 동일한 문제를 다른 알고리즘으로 해결할 수 있게 하는 디자인 패턴
* ‘행위(Behavioral) 패턴’의 하나 (아래 참고)
   * 즉, 전략을 쉽게 바꿀 수 있도록 해주는 디자인 패턴이다.
   * 전략이란 어떤 목적을 달성하기 위해 일을 수행하는 방식, 비즈니스 규칙, 문제를 해결하는 알고리즘 등
   * 특히 게임 프로그래밍에서 게임 캐릭터가 자신이 처한 상황에 따라 공격이나 행동하는 방식을 바꾸고 싶을 때 스트래티지 패턴은 매우 유용하다.



### 각각의 역활이 수행하는 작업
![스트래티지패턴 기본 구조](https://gmlwjd9405.github.io/images/design-pattern-strategy/strategy-pattern.png)

* Strategy
    * 인터페이스나 추상 클래스로 외부에서 동일한 방식으로 알고리즘을 호출하는 방법을 명시
* ConcreteStrategy
    * 스트래티지 패턴에서 명시한 알고리즘을 실제로 구현한 클래스
* Context
    * 스트래티지 패턴을 이용하는 역할을 수행한다.
* 필요에 따라 동적으로 구체적인 전략을 바꿀 수 있도록 setter 메서드(‘집약 관계’)를 제공한다.


### 참고
* 행위(Behavioral) 패턴
    * 객체나 클래스 사이의 알고리즘이나 책임 분배에 관련된 패턴
    * 한 객체가 혼자 수행할 수 없는 작업을 여러 개의 객체로 어떻게 분배하는지, 또 그렇게 하면서도 객체 사이의 결합도를 최소화하는 것에 중점을 둔다.
* 집약 관계
    * 참조값을 인자로 받아 필드를 세팅하는 경우
    * 전체 객체의 라이프타임과 부분 객체의 라이프 타임은 독립적이다.
    * 즉, 전체 객체가 메모리에서 사라진다 해도 부분 객체는 사라지지 않는다.



### 간단예시

~~~java
public abstract class Poketmon {

    private String name;
    private int evolution;

    public int getEvolution() {
        return evolution;
    }

    public void setEvolution(int evolution) {
        this.evolution = evolution;
    }
    public abstract void attack();
    public abstract void defense();
}
~~~
~~~java
public class Pikachu extends Poketmon {

    @Override
    public void attack(){
        System.out.println("십만볼트!!!");
    }

    @Override
    public void defense() {
        System.out.println("고속이동!!!");
    }
}
~~~
~~~java
public class Fieri extends Poketmon {

    @Override
    public void attack() {
        System.out.println("불꽃세례!!!");
    }

    @Override
    public void defense() {
        System.out.println("고속이동!!!");
    }
}
~~~

* 문제점
1. 기존 포켓몬의 공격을 수정하는 경우
    * 새로운 기능으로 변경하려고 기존 코드의 내용을 수정해야 하므로 OCP에 위배된다.
    * 또한 포켓몬들의 defense() 메서드의 내용이 중복된다. 이런 중복 상황은 많은 문제를 야기하는 원인이 된다.
    * 만약 공격또는 회피 방식에 문제가 있거나 새로운 방식으로 수정하려면 모든 중복 코드를 일관성있게 변경해야만 한다.

1. 이미 생성된 포켓몬이 진화를 해서 같은 attack() 이어도 다른 기술이 나와야 한다면?
~~~java
public class Pikachu extends Poketmon {

    @Override
    public void attack(){
        switch (getEvolution()){
            case 0:
                System.out.println("십만볼트!!!");
                break;
            case 1:
                System.out.println("백만볼트!!!");
            case 2:
                System.out.println("천만볼트!!!");
        }
    }

    @Override
    public void defense() {
        System.out.println("고속이동!!!");
    }
}
~~~

### 해결방법
* 문제를 해결하기 위해서는 무엇이 변화되었는지 찾은 후에 이를 클래스로 캡슐화해야 한다.
     * 예제에서 변화되면서 문제를 발생시키는 요인은 포켓몬의 공격 방식의 변화 이다.
     * 이를 캡슐화하려면 외부에서 구체적인 방어 방식과 공격 방식을 담은 구체적인 클래스들을 은닉해야 한다.
     * 공격과 방어를 위한 인터페이스를 각각 만들고 이들을 실제 실현한 클래스를 만들어야 한다.
![구조예시](https://gmlwjd9405.github.io/images/design-pattern-strategy/strategy-solution.png)

* 포켓몬 클래스가 방어 기능과 공격 기능을 이용하는 클라이언트 역할을 수행
* 구체적인 방어, 공격 방식이 DefenseStrategy와 AttackStrategy 인터페이스에 의해 캡슐화되어 있다.
* 이 인터페이스들이 일종의 방화벽 역할을 수행해 Poketmon 클래스의 변경을 차단해준다.
* 스트래티지 패턴을 이용하면 새로운 기능의 추가가 기존의 코드에 영향을 미치지 못하게 하므로 OCP를 만족 하는 설계가 된다.
* 이렇게 변경된 새로운 구조에서는 외부에서 로봇 객체의 이동, 공격 방식을 임의대로 바꾸도록 해주는 setter 메서드가 필요하다.
     * setDefenseStrategy, setAttackStrategy
     * 이렇게 변경이 가능한 이유는 상속 대신 ‘집약 관계’를 이용했기 때문이다.
     * 집약관계란
          * 한 클래스가 다른 클래스를 포함하는 관계. '전체'와 '부분'의 관계이며, '전체'에 해당하는 클래스를 빈 마름모 화살표로 가리켜서 표시한다. 부분에 해당하는 객체를 다른 객체와 공유할 수 있는 경우에 집약 관계로 나타낸다. 이때, 전체 객체가 메모리에서 사라진다 해도 부분 객체는 사라지지 않는다
~~~java
public abstract class Poketmon {

    private String name;
    private int evolution;

    private AttackStrategy attackStrategy;
    private DefenseStrategy defenseStrategy;

    public AttackStrategy getAttackStrategy() {
        return attackStrategy;
    }

    public void setAttackStrategy(AttackStrategy attackStrategy) {
        this.attackStrategy = attackStrategy;
    }

    public DefenseStrategy getDefenseStrategy() {
        return defenseStrategy;
    }

    public void setDefenseStrategy(DefenseStrategy defenseStrategy) {
        this.defenseStrategy = defenseStrategy;
    }

    public int getEvolution() {
        return evolution;
    }

    public void setEvolution(int evolution) {
        this.evolution = evolution;
    }

    //동작부
    public void attack(){
        attackStrategy.attack();
    }
    public void defense(){
        defenseStrategy.defense();
    }
}

~~~
~~~java
public interface AttackStrategy {
    void attack();
}
~~~
~~~java
public class HTVoltsAttack implements AttackStrategy {
    @Override
    public void attack() {
        System.out.println("십만볼트!!!!!");
    }
}
~~~
~~~java
public class MillionVoltsAttack implements AttackStrategy {
    @Override
    public void attack() {
        System.out.println("백만볼트!!!!!");
    }
}
~~~
~~~java
public class PoketmonMain {
    public static void main(String[] args) {

        //사전작업
        PoketmonFactory poketmonFactory = PoketmonFactory.getInstance();
        AttackStrategy htVoltsAttack = new HTVoltsAttack();
        AttackStrategy millionVoltsAttack = new MillionVoltsAttack();
        DefenseStrategy highSpeedMoveDefense = new HighSpeedMoveDefense();


        //게임시작
        System.out.println("포켓몬 월드에 오신것을 환영합니다!!!!!");
        Poketmon pika = poketmonFactory.getPoketmon("피카츄");
        pika.setAttackStrategy(htVoltsAttack);
        pika.setDefenseStrategy(highSpeedMoveDefense);

        System.out.println("피카츄 공격---------------");
        pika.attack();
        pika.defense();

        System.out.println("피카츄 라이츄로 진화---------------");
        pika.setEvolution(1);
        pika.setAttackStrategy(millionVoltsAttack);
        pika.attack();
        pika.defense();
    }
}
~~~


출처 : https://gmlwjd9405.github.io/2018/07/06/strategy-pattern.html 및 내머리