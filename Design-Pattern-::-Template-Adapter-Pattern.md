어댑터 패턴(Adapter Pattern)
###   정의
어댑터 패턴은 한 클래스의 인터페이스를 사용하고자 하는 다른 인터페이스로 변환할 때 주로 사용하며, 
이를 이용하면 인터페이스 호환성이 맞지 않아 같이 쓸 수 없는 클래스를 연관 관계로 연결해서 사용할 수 있게 해주는 패턴.

![어댑터 패턴](https://t1.daumcdn.net/cfile/tistory/99529633599FB02015)

장점
* 관계가 없는 인터페이스 간 같이 사용 가능
* 프로그램 검사 용이
* 클래스 재활용성 증가 등


### 각각의 역활이 수행하는 작업

![어댑터 패턴](https://t1.daumcdn.net/cfile/tistory/99B1863B5AFA710332)

* Target : 어댑터를 적용할 클래스
* Adapter : 어댑터
* Adaptee : 어댑터들을 정의하는 interface
* 구현방식
    * 상속
    * 집합관계 사용



### 간단예시

* 공통으로 사용할 PG 사 클래스
~~~java
public class Lgu {
    public void lguPayment(){
        System.out.println("LGU 결제");
    }

    public void lguRefund(){
        System.out.println("LGU 환불");
    }
}
~~~
~~~java
public class Payco {

    public void paycoPayment(){
        System.out.println("페이코 결제");
    }

    public void paycoRefund(){
        System.out.println("페이코 환불");
    }
}
~~~
~~~java
public interface PgAdapter {

    void payment();
    void refund();
}
~~~
~~~java
public class PgAdapterFactory {

    public PgAdapter getAdapter(String pg_code){
        switch (pg_code){
            case "payco":
                return new PaycoAdapter();
            default:
                return new LguAdapter();
        }
    }
}
~~~

* 상속방식 Adapter
~~~java
public class LguAdapter extends Lgu implements PgAdapter {

    @Override
    public void payment() {
        System.out.println("Lgu 어댑터 사용");
        lguPayment();
    }

    @Override
    public void refund() {
        System.out.println("Lgu 어댑터 사용");
        lguRefund();
    }
}
~~~
~~~java
public class PaycoAdapter extends Payco implements PgAdapter {

    @Override
    public void payment() {
        System.out.println("payco 어댑터 사용");
        paycoPayment();
    }

    @Override
    public void refund() {
        System.out.println("payco 어댑터 사용");
        paycoRefund();
    }
}
~~~
~~~java
public class Main {
    public static void main(String[] args) {
        PgAdapterFactory pgAdapterFactory = new PgAdapterFactory();

        pgAdapterFactory.getAdapter("payco").payment();
        pgAdapterFactory.getAdapter("payco").refund();
    }
}
~~~
~~~java
결과화면

payco 어댑터 사용
페이코 결제
payco 어댑터 사용
페이코 환불
~~~


* 집합관계 사용
~~~java
public class LguAdapter implements PgAdapter {

    private Lgu lgu = new Lgu();


    @Override
    public void payment() {
        System.out.println("Lgu 어댑터 사용");
        lgu.lguPayment();
    }

    @Override
    public void refund() {
        System.out.println("Lgu 어댑터 사용");
        lgu.lguRefund();
    }
}
~~~
~~~java
public class PaycoAdapter implements PgAdapter {

    private Payco payco = new Payco();

    @Override
    public void payment() {
        System.out.println("payco 어댑터 사용");
        payco.paycoPayment();
    }

    @Override
    public void refund() {
        System.out.println("payco 어댑터 사용");
        payco.paycoRefund();
    }
}
~~~
~~~java
public class Main {
    public static void main(String[] args) {
        PgAdapterFactory pgAdapterFactory = new PgAdapterFactory();

        pgAdapterFactory.getAdapter("lgu").payment();
        pgAdapterFactory.getAdapter("lgu").refund();
    }
}
~~~
~~~java
결과 화면

Lgu 어댑터 사용
LGU 결제
Lgu 어댑터 사용
LGU 환불
~~~

### 마무리