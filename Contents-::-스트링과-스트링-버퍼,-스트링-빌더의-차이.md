# String, StringBuffer, StringBuilder

## 공통점
String (문자열)을 저장하고 관리하기 위한 **클래스**

## 차이점

### String
**1. String은 '참조 자료형'이자 '불변클래스'이다.**
* 참조 자료형?
* 참조 자료형이란 기본형(int, double, boolean, char etc..)을 제외한 모든 자료형으로 실제 데이터 값이 참조형 변수에 저장되는 것이 아닌 데이터의 주소값이 저장되는 형태
~~~java
// 아래 코드에서 몇 개의 객체가 생성될까

String name1 = "cat"; // 1 리터럴 생성 방식

String name2 = "cat"; // 2 리터럴 생성 방식

String name3 = new String("cat");  // 3 new 생성자 방식
~~~

* String 클래스는 자바에 내장된 클래스로 위와 같이 new 생성자로 새로운 객체를 생성할 수도 있고, " "안에 값을 입력하여 생성할 수도 있음.
* 다른 참조 자료형과의 가장 큰 차이점은 '불변' 하다는 특징을 가지고 있음, 즉 한번 객체가 생성돼서(JVM HEAP 영역) 저장된 값은 변하지 않음.
* 예를들어 아래의 경우 catcat값을 가지는 새로운 객체를 만들고 name3는 해당 인스턴스를 참조하게 되며, 기존 데이터인 cat은 GC에 의해 소멸
~~~java
name3 = name3 + name3;
~~~
* 이렇듯 String 연산은 매번 새로운 인스턴스를 생성하기 때문에 메모리 관리 측면에서 매우 비효율적
* 이러한 이유로 만들어진 영역이 JVM heap 영역 내 String Constant Pool
* 이 영역에는 리터럴 방식으로 기존에 만들어진 문자열 값이 저장됨.

![image](https://user-images.githubusercontent.com/47829414/75697340-45bad500-5cf0-11ea-9763-9b3544c648a0.png)

* 따라서 name1, name2와 같은 ""로 생성된 같은 값을 가지는 String 객체는 같은 레퍼런스를 가지게 됨.
~~~java
System.out.println(name1 == name2) // true
System.out.println(name2 == name3) // false
~~~

**2. 추가**
~~~java
String b1 = new String("banana");
String b2 = new String("banana");
String b3 = "banana";

System.out.println(b1 == b1.intern()); // 1
System.out.println(b3 == b1.intern()); // 2

~~~

* intern() 메소드는 Heap 메모리에 있는 String 객체는 String Constant Pool로 이동하게 된다. 따라서 1의 출력 값은 false가 되고, 2의 출력 값은 true가 된다.


### StringBuffer, StringBuilder
**1. String 클래스와의 가장 큰 차이점은 가변특징을 갖고 있음**
* 즉, 문자열을 연산할 때 new 생성자를 이용해 문자열 클래스를 한 번만 만들며, 문자열 연산이 실행될 때 메모리의 값을 변경시켜 문자열을 변경함
* 이 뜻은 String 클래스와 달리 연산마다 새로운 객체를 생성하지 않기 때문에 문자열 연산이 자주 이루어 지는 로직에 성능이 좋음

**2. StringBuffer, StringBuilder**
* StringBuffer 클래스 : synchronized 키워드가 제공되어, 멀티쓰레드 환경에 적합( = Thread safe)
* StringBuilder 클래스 : synchronized 키워드가 제공되지 않아, 싱글쓰레드 환경에 적합

~~~java
public class StringBuilderTest implements Runnable {
    StringBuilder stringBuilder;

    public StringBuilderTest() {
        stringBuilder = new StringBuilder();
    }

    @Override
    public void run() {
        for (int i = 0; i < 10000; i++) {
            addchar();
        }
    }

    private void addchar() {
        try {
            stringBuilder.append("A");
            stringBuilder.append("A");
            stringBuilder.append("A");
            stringBuilder.deleteCharAt(0);
            stringBuilder.append("A");
            stringBuilder.append("A");
            stringBuilder.append("A");
            stringBuilder.deleteCharAt(0);
            stringBuilder.deleteCharAt(0);
            stringBuilder.deleteCharAt(0);
            stringBuilder.deleteCharAt(0);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public static void main(String[] args) {

        StringBuilderTest stringBuilderTest = new StringBuilderTest();

        Thread thread1 = new Thread(stringBuilderTest);
        Thread thread2 = new Thread(stringBuilderTest);

        thread1.start();
        thread2.start();

        try {
            thread1.join();
            thread2.join();
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        System.out.println(stringBuilderTest.stringBuilder.length());  // 19290

    }
}
~~~


~~~java
public class StringBufferTest implements Runnable {
    StringBuffer stringBuffer;

    public StringBufferTest() {
        stringBuffer = new StringBuffer();
    }

    @Override
    public void run() {
        for (int i = 0; i < 10000; i++) {
            addchar();
        }
    }

    private void addchar() {
        try {
            stringBuffer.append("A");
            stringBuffer.append("A");
            stringBuffer.append("A");
            stringBuffer.deleteCharAt(0);
            stringBuffer.append("A");
            stringBuffer.append("A");
            stringBuffer.append("A");
            stringBuffer.deleteCharAt(0);
            stringBuffer.deleteCharAt(0);
            stringBuffer.deleteCharAt(0);
            stringBuffer.deleteCharAt(0);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public static void main(String[] args) {

        StringBufferTest stringBufferTest = new StringBufferTest();

        Thread thread1 = new Thread(stringBufferTest);
        Thread thread2 = new Thread(stringBufferTest);

        thread1.start();
        thread2.start();

        try {
            thread1.join();
            thread2.join();
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        System.out.println(stringBufferTest.stringBuffer.length()); // 20000

    }
}
~~~


* StringBuffer의 경우 동기화의 지원으로 단일 성능으로만 따지면 StringBuilder > StringBuffer 이며 append()연산이 약 1억 6천만 수행될 때 약 1.8배 차이가 난다고 함(유의미한지 모르겠지만 이정도의 성능 차이면 Thread Safe한 StringBuffer로 쓰는게 낫지 않을까)

![image](https://user-images.githubusercontent.com/47829414/75950258-0658d800-5eec-11ea-80de-f3705746d04a.png)

* JDK 1.5 이상 버전 부터는 String 클래스에 '+' 연산자를 사용해도 내부적으로 StringBuilder 의 append() 메소드를 사용하기 때문에 성능차이가 없다는 의견이 있지만, 반복문 '+'연산이 많을수록 new StringBuilder()가 생성되기 때문에 성능저하 이슈가 있음.

* String 클래스의 + 연산을 수십만번이나 할 경우가 있나? 하는 의견도 있지만 String의 길이가 길다면 단 한번의 + 연산을 해도 성능저하 이슈가 있음.

* 예를들어 글자수 길이가 1MB(길이가 100만)인 String 변수 str이 있다고 가정한다면, 
~~~java
String str += 'a'
~~~
수행할 때 new StringBuilder(str).append(a)로 컴파일 되는 것은 분명하지만, 100만 길이를 통째로 읽어서 메모리에 100만개의 공간이 연속된 곳을 찾아 할당하여 append(a)를 수행하기 때문에 매우 비효율적이다.

### 정리
* **String 클래스는 불변객체이기 때문에 문자열의 연산이 많은 로직에서는 부적합, 하지만 조회가 많은 환경에서는 성능이 가장 좋다.**
* **StringBuffer, StringBuilder 클래스는 가변객체이기 때문에 문자열 연산이 많이 수행되는 환경에 적합하며, StringBuffer 클래스는 동기화가 지원되므로 멀티쓰레드 환경에 적합하다.**



