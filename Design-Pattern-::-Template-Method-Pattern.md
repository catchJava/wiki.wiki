# 템플릿 메소드 패턴



## 정의
어떤 작업을 처리하는 일부분을 서브 클래스로 캡슐화해 전체 일을 수행하는 구조는 바꾸지 않으면서 특정 단계에서 수행하는 내역을 바꾸는 패턴

* 알고리즘의 **구조를 메소드에 정의**하고
* 하위 클래스에서 알고리즘의 구조를 변경하지 않고
* 알고리즘을 **재정의** 하는 패턴

## 어디에 사용될까?

* 구현하려는 기능의 알고리즘이 일정한 프로세스가 있을 경우
* 구현하려는 기능의 알고리즘의 변경 가능성이 있을 경우


## 어떻게 구현할까?
1. 구현하고자 하는 알고리즘을 여러단계 즉 세분화 한다.
2. 세분화된 단계를 메소드로 선언 한다.
3. 알고리즘을 호출하는 템플릿 메소드를 만든다.
4. 하위 클래스에서 선언된 메소드들을 정의한다.


## 기본 설계
![템플릿메소드패턴 기본구조](https://user-images.githubusercontent.com/47829414/74857258-c7247600-5386-11ea-814a-7ce1d7e4f0f5.png)


## 예제

### 프로그램 목표

* 신작 게임의 접속을 구현해보자 ( requestConnection(String userParam) : String )

### 프로그램 구현을 위한 알고리즘

1. 보안과정 : 유저가 입력한 id pw값을 암복호화 한다. ( doSecurity(String string) : String )
2. 인증과정 : 유저가 입력한 id pw값을 검증한다. ( authentication(String id, String password) : boolean )
3. 권한과정 : 유저가 유료 or 무료 or 운영자 or 권한이 없는지 확인한다. ( authorization(String userId) : int)
4. 접속과정 : 유저에게 접속 완료 정보를 넘겨준다. ( connection(String info) : String)

### 코드

***
**템플릿 메서드와 알고리즘 단계를 정의하는 클래스**
~~~java
public abstract class AbstGameConnectionHelper {

    // 알고리즘의 단계 외부에서 접근하지 못하도록 접근제어지시자 지정
    protected abstract String doSecurity(String string);

    protected abstract boolean authentication(String id, String password);

    protected abstract int authorization(String userId);

    protected abstract String connection(String info);


    // 템플릿 메소드
    public String requestConnection(String userParam) {

        // 보안 작업 -> 암호화된 유저 정보를 복호화 한다.
        String userInfo = doSecurity(userParam);


        //복호화된 유저 정보를 할당 받는다.
        String id = "ilhwan";
        String pw = "123123123";

        // 아이디와 비밀번호의 유효성을 검사한다.
        if (!authentication(id, pw)) {
            throw new Error("아이디 암호 불일치");
        }

        // 유저정보의 권한정보를 가져온다.
        int i = authorization(id);
        switch (i){
            case 1 : // 무료회원
                break;
            case 2 : // 유료회원
                break;
            case 3 : // 권한없음
                break;
            case 4: // 운영자
                break;
        }

        return connection(userParam);
    }
}
~~~


***
**알고리즘 단계를 구현하는 서브클래스**



~~~java
public class DefaultGameConnectionHelper extends AbstGameConnectionHelper {

    @Override
    protected String doSecurity(String userParam) {
        System.out.println("디코드 작업");
        return userParam;
    }

    @Override
    protected boolean authentication(String id, String password) {
        System.out.println("아이디 암호 확인 과정");

        if (true) {
            return true;
        } else {
            return false;
        }
    }

    @Override
    protected int authorization(String userId) {
        System.out.println("권한 확인");

        return 0;
    }

    @Override
    protected String connection(String info) {
        System.out.println("마지막 접속 단계");
        return "LOGIN SUCCESS";
    }
}
~~~


***
**템플릿 메소드 패턴 실행 클래스**

~~~java
public class MainGameConnection {
    public static void main(String[] args) {

        AbstGameConnectionHelper helper = new DefaultGameConnectionHelper();

        helper.requestConnection("아이디와 암호");
    }
}
~~~


***
**실행결과**
~~~java
디코드 작업
아이디 암호 확인 과정
권한 확인
기타 상황
마지막 접속 단계
~~~

### 게임접속 기능에 추가 기능이 필요하다면?
추상 메서드를 정의하는 클래스 즉 DefaultGameConnectionHelper에서 즉 서브클래스에서 추가기능을 개발하면 된다.



_**추가 요구사항으로 미성년자일 경우 셧다운제에 의하여 10시가 지났다면 권한 회수**_


~~~java
@Override
    int authorization(String userId) {
        System.out.println("권한 확인");

        /*
        추가 요구사항으로 미성년자일 경우
        셧다운제에 의하여 10시가 지났다면 권한 회수
         */
        return 0;
    }
~~~




