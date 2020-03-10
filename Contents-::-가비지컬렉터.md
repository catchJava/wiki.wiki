# 가비지 컬렉터 (Garbage Collector)

## Java가 편리한 이유 = GC
C나 C++에서는 OS레벨의 메모리에 직접 접근하기 때문에 개발자가 명시적으로 메모리를 해제해주어야 한다. 그렇지 않으면 memory leak이 발생하게 되고, 현재 실행중인 프로그램에서 memory leak이 발생하면 다른 프로그램에도 영향을 기칠 수 있다.

반면, Java는 OS의 메모리 영역에 직접적으로 접근하지 않고 JVM 이라는 가상머신을 이용해 간접적으로 접근한다. 또, JVM은 오브젝트가 필요해지지 않는 시점에 알아서 메모리를 확보한다. (가비지 컬렉터가 알아서 메모리 관리를 해준다)

> Heap 영역의 오브젝트 중 stack에서 접근 불가능한(Unreachable) 오브젝트들은 가비지 컬렉션의 대상이 된다.

예)
~~~java
String url = "https://";
url += "yabooong.github.io";
~~~

![stack and heap](https://s3.ap-northeast-2.amazonaws.com/yaboong-blog-static-resources/java/java-memory-management_heap-12.png)

기존의 "https://"라는 문자열을 레퍼런스 하고 있는 변수는 아무것도 없으므로 Unreachable 오브젝트가 된다.

## 가비지 컬렉션 과정
