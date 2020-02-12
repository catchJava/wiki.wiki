# Observer Pattern (옵저버 패턴)
> Observer 뜻 : 관찰자, 보는사람, 목격자

## 정의
상태를 가지고 있는 주체 객체와 상태의 변경을 알아야 하는 관찰 객체(Observer Object)가 존재하며 이들의 관계는 1:1이 될 수도 있고 1:N이 될 수가 있다.

서로의 정보를 넘기고 받는 과정에서 정보의 단위가 클 수록, 객체들의 규모가 클 수록, 각 객체들의 관계가 복잡할 수록 점점 구현하기 어려워지고 복잡성이 매우 증가할 것이다. 이러한 기능을 할 수 있도록 가이드라인을 제시해 주는 것이 바로 옵저버 패턴이다.

## 예시
잡지를 발행하는 잡지사와 그 잡지를 매달 구독하는 독자들과의 관계, 신문사와 정기구독자들, 인터넷 까페에 속한 회원과 매달 공지사항을 날려주는 운영진들과의 관계 등

뉴스를 예로 들어보자.
매일 뉴스를 제공하는 뉴스머신이 있고, 뉴스를 얻고자 하는 고객들은 Publishing 해주는 존재와의 관계를 맺고(계약 등) 꾸준히 정보를 얻어간다. 이렇게 지속되다가 더 이상 정보를 원하지 않을 경우 관계를 끊을 수 있다.(계약 해지)
객체와의 관계를 맺고 끊으며 객체의 상태가 변경되면 그 정보를 Observer에게 알려주는 방법을 알아보자.

![옵저버패턴그림](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile9.uf.tistory.com%2Fimage%2F2214233B56A4D98611449A)

- Publisher : Observer를 받아 등록시키고(add), 명단에서 제외하고(delete), 등록된 Observer들에게 정보를 알려주는(notifyObserver) 3가지 Method를 정의
- Observer : 정보를 업데이트 해주는 update Method를 정의
- NewsMachine : 정보를 제공하는 Publisher. Observer 객체들을 가지고 있다.
- AnnualSubscriber : 매년 정기구독자. NewsMachine이 새로운 뉴스를 notifyObserver 할때마다 update가 호출된다.
- EventSubscriber : 이벤트 고객. NewsMachine이 새로운 뉴스를 notifyObserver 할때마다 update가 호출된다.

1. Observer 인터페이스 정의
~~~java
public interface Observer {
    public void update(String title, String news);
}
~~~
2. Publisher 인터페이스 정의
~~~java
public interface Publisher {
    public void add(Observer observer);
    public void delete(Observer observer);
    public void notifyObserver();
}
~~~
3. NewsMachine 클래스
~~~java
import java.util.ArrayList;

public class NewsMachine implements Publisher {
    private ArrayList<Observer> observers;
    private String title;
    private String news;

    public NewsMachine() {
        observers = new ArrayList<>();
    }

    @Override
    public void add(Observer observer) {
        observers.add(observer);
    }

    @Override
    public void delete(Observer observer) {
        int index = observers.indexOf(observer);
        observers.remove(index);
    }

    @Override
    public void notifyObserver() {
        for(Observer observer : observers) {
            observer.update(title, news);
        }
    }

    public void setNewsInfo(String title, String news) {
        this.title = title;
        this.news = news;
        notifyObserver();
    }
}
~~~
4. AnnualSubscriber 클래스
~~~java
public class AnnualSubscriber implements Observer {
    private String newsString;
    private Publisher publisher;

    public AnnualSubscriber(Publisher publisher) {
        this.publisher = publisher;
        publisher.add(this);
    }

    @Override
    public void update(String title, String news) {
        this.newsString = title + "\n>> " + news;
        display();
    }

    private void display() {
        System.out.println("========== 오늘의 뉴스 (정기구독자용) ==========");
        System.out.println(newsString);
    }
}
~~~
5. EventSubscriber 클래스
~~~java
public class EventSubscriber implements Observer {
    private String newsString;
    private Publisher publisher;

    public EventSubscriber(Publisher publisher) {
        this.publisher = publisher;
        publisher.add(this);
    }

    @Override
    public void update(String title, String news) {
        this.newsString = title + "\n>> " + news;
        display();
    }

    private void display() {
        System.out.println("==== 뉴스 (이벤트 유저) ====");
        System.out.println(newsString);
    }

    public void withdraw() {
        publisher.delete(this);
    }
}
~~~
6. main()
~~~java
public class MainClass {
    public static void main(String[] args) {
        NewsMachine newsMachine = new NewsMachine();
        AnnualSubscriber annualSubscriber = new AnnualSubscriber(newsMachine);
        EventSubscriber eventSubscriber = new EventSubscriber(newsMachine);

        newsMachine.setNewsInfo("오늘의 날씨", "맑음");

        eventSubscriber.withdraw(); // 구독 해제

        newsMachine.setNewsInfo("주요 뉴스", "아카데미 4관왕 '기생충'");
    }
}
~~~
7. 실행결과
~~~java
========== 오늘의 뉴스 (정기구독자용) ==========
오늘의 날씨
>> 맑음
==== 뉴스 (이벤트 유저) ====
오늘의 날씨
>> 맑음
========== 오늘의 뉴스 (정기구독자용) ==========
주요 뉴스
>> 아카데미 4관왕 '기생충'
~~~
1번째에는 두 구독자 모두 뉴스를 받았고,
2번째 뉴스에는 구독을 취소한 이벤트구독자는 제외되었다.

## 옵저버 패턴이 어디에 쓰일까?
JAVA의 Swing이나 Android의 View나 Button 등의 위젯의 각종 이벤트를 받을 때 쓰인다. Android 에서 흔히 사용되는 버튼을 살펴보자.
버튼은 항상 클릭이라는 이벤트가 있으며 이 이벤트는 OnClickListener 라는 인터페이스로 구성되어있다. 즉 버튼이라는 객체가 Publisher가 되고 OnClickListener가 Observer가 된다고 볼 수 있다. 버튼에서 상태가 변경(클릭 될 경우)된다면 OnClickListener로 알려준다. 

## 정리
- 옵저버 패턴은 한 객체의 상태가 바뀌면 그 객체에 의존하는 다른 객체들에게 연락이 가고 자동으로 정보가 갱신되는 1:N 의 관계를 정의한다.
- 연결은 인터페이스를 이용하여 느슨한 결합성을 유지한다. 주체, 옵저버 인터페이스를 적용한다.
- Swing, Android 등에서 UI관련된 곳에서 이 옵저버 패턴이 많이 사용된다. (물론 이보다 더 많다)


## 참고자료
https://flowarc.tistory.com/entry/디자인-패턴-옵저버-패턴Observer-Pattern