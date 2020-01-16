![](http://mblogthumb3.phinf.naver.net/20111024_54/moonmare_sj_1319453881893riEfx_GIF/%C4%BF%B8%C7%B5%E5SCScrnShot_102111_195223.gif?type=w420)

# 커맨드 패턴(Command Pattern)  
## 정의
> 요구사항을 객체로 캡슐화 할 수 있으며, 매개변수를 써서 여러 가지 다른 요구 사항을 집어넣을수 있다.
> 또한 요청 내역을 큐에 저장하거나 로그로 기록할수 도있으며 작업취소 기능도 지원가능 하다.  
> 커맨드 패턴에는 명령(command), 수신자(receiver), 발동자(invoker), 클라이언트(client)의 네개의 용어가 항상 따른다.  
> ![](https://upload.wikimedia.org/wikipedia/commons/8/8e/Command_Design_Pattern_Class_Diagram.png)  
> [위키백과](https://ko.wikipedia.org/wiki/%EC%BB%A4%EB%A7%A8%EB%93%9C_%ED%8C%A8%ED%84%B4)

     1. 수신자(Receiver) : 행동을 하는 객체 , 제어 장치 (여러가지 할 수 있는 행동들이 담길 수 있음)
     2. 커맨드(Command) : 수신자(Receiver)의 정보 + 행동이 들어 있는 객체 -> 수신자(Receiver)의 행위
     3. 발동자(Invoker) : 커맨드(Command)를 저장함 -> 수신자(Receiver)가 어떠한 행동을 할 지 설정해 주는 행위
     4. 클라이언트(Client) : 커맨드(Command) 객체를 생성, 발동자(Invoker)를 통해 수신자(Receiver)에게 할 행동을 전달함

## 예시
    회사 업무를 예로 들어보자.

    1. 대표가 기획자에게 웹 기능 개발을 요청한다.  
    2. 기획자는 대표의 요청에 따라 기획서를 작성한다.  
    3. 기획자는 작성된 기획서를 개발팀에 전달하여 개발 요청한다.  
    4. 개발자는 작성된 기획서에 따라 기능을 개발한다.  

    Client : 대표
    Receiver : 개발자  
    Invoker : 기획자  
    Command : 기획서  
    execute() : 개발 요청  
    Action() : 개발 시작  

* 기획서 인터페이스 정의하기(Command)
~~~java
public interface Command {
    public void execute();
}
~~~
    커맨드 객체에는 execute() 메소드 하나밖에 지원 하지 않는다. 
    하지만 나중에 여기에 작업 취소 기능을 위해 cancel() 메소드 등을 추가할 수 있다.

* 개발자 객체 만들기 (Receiver)
~~~java
public class Developer {
    public void start() {
        System.out.println("개발 시작!");
    }
}
~~~

* 인터페이스를 상속받는 커맨드 객체 만들기
~~~java
public class Develop implements Command {
    Developer developer; 
        
    public Develop(Developer developer) {
        this.developer = developer;
    }
 
    public void execute() {
        developer.start();
    }
}
~~~

* 기획자 객체 만들기(Invoker)
~~~java
public class Planner {
    
    Command plan;
 
    public Planner() {}
    
    public void setCommand(Command command) {plan = command;}
    
    public void completed() { plan.execute(); }
 
}
~~~
    커맨드 객체를 저장하는 Invoker 객체를 만든다.  
    클라이언트 객체에서 completed() 메소드를 호출하면 저장된 커맨드 객체에서 execute() 메소드를 호출하게 된다. 


* 대표 객체 만들기(Client)
~~~java
public class Ceo {
    public static void main(String[] args) {
        Planner planner = new Planner();
        Developer developer = new Developer();
        Develop develop = new Develop(developer);
        
        planner.setCommand(develop);
        planner.completed();
    }
}
~~~

    사용자는 커맨드 객체를 만들어, 인보커 객체인 Planner 객체로 setCommand() 메소드를 통해 전달합니다.
    그리고 클라이언트 객체가 completed() 메소드를 호출하면 execute() 메소드가 호출되면서, 개발자의 start()메소드가 연달아 호출되어
    "개발 시작!"이라는 텍스트가 노출된다.

* 디자인도 같이 진행해보자!
~~~java
public class Ceo {
    public static void main(String[] args) {
        Planner planner = new Planner();
        Designer designer = new Designer();
        Design design = new Design(designer);

        Developer developer = new Developer();
        Develop develop = new Develop(developer);
        
        planner.setCommand(design);
        planner.completed();

        planner.setCommand(develop);
        planner.completed();

    }
}
~~~

## 장단점
    장점 : 요청부와 동작부를 분리시켜주기 때문에 시스템의 결합도를 낮출 수 있으며, 각 객체들이 수정되어도 다른 객체가 영향을 받지 않는다.
    단점 : Receiver의 동작이 추가된다면 그 동작에 대한 클래스를 만들어야 하기 때문에, 다소 많은 잡다한 클래스들이 추가된다는 단점이 있다.

## 어디서 쓰고 있을까?
Java의 Thread가 전형적인 Command 패턴의 형태라 할 수 있다.
~~~java
public class Main {
  public static void main(String[] args) {
    Thread t = new Thread(new Command());
    t.start();  /* run을 실행하지만 Command가 무엇을 하는지는 모른다 */
  }
}

class Command implements Runnable {
  @Override
  public void run() {
    System.out.println("RUN!");
  }
}
~~~