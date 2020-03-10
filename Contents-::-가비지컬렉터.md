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

- Young Generation 영역 : 새롭게 생성한 객체가 위치한다. 많은 객체가 이 영역에서 생성되었다가 사라지며 이를 Minor GC라고 한다.
- Old Generation 영역 : 접근불가능한 상태가 되지않아 Young 영역에서 살아남은 객체가 이 영역으로 복사된다. Young영역보다 크게 할당되며 GC는 적게 발생한다. 이 영역에서 객체가 사라질 때 Major GC 또는 Full GC가 발생한다.

Young 영역은 Eden 영역과 2개의 Survivor 영역으로나뉜다. New 를 이용해서 객체를 생성하면 이는 Eden 영역에 위치하게 된다. Eden 영역에서 GC가 한번 발생 후 살아남은 객체는 Survivor 영역 중 하나로 이동한다. 이 때 객체가 Eden 영역에서 Survivor1, Survivor2 영역으로 이동할 때 Minor GC 가 수행된다.

지속적인 Eden 영역에서의 GC 이후 Survivor 영역으로 객체가 계속 쌓이고 Survivor 영역 내 빈곳으로 살아남은 객체들이 이동한다. 이러한 과정을 계속 반복 후 Survivor 영역들이 가득차게 되면, 남은 객체가 Old 영역으로 이동한다.

![on-heap memory](https://www.waitingforcode.com/public/images/articles/jvm_heap_java8.png)

1. 새로운 오브젝트는 Eden 영역에 할당된다. 두개의 Survivor Space 는 비워진 상태로 시작한다.
1. Eden 영역이 가득차면, MinorGC 가 발생한다.
1. MinorGC 가 발생하면, Reachable 오브젝트들은 S0 으로 옮겨진다. Unreachable 오브젝트들은 Eden 영역이 클리어 될때 함께 메모리에서 사라진다.
1. 다음 MinorGC 가 발생할때, Eden 영역에는 3번과 같은 과정이 발생한다. Unreachable 오브젝트들은 지워지고, Reachable 오브젝트들은 Survivor Space 로 이동한다. 기존에 S0 에 있었던 Reachable 오브젝트들은 S1 으로 옮겨지는데, 이때, age 값이 증가되어 옮겨진다. 살아남은 모든 오브젝트들이 S1 으로 모두 옮겨지면, S0 와 Eden 은 클리어 된다. Survivor Space 에서 Survivor Space 로의 이동은 이동할때마다 age 값이 증가한다.
1. 다음 MinorGC 가 발생하면, 4번 과정이 반복되는데, S1 이 가득차 있었으므로 S1 에서 살아남은 오브젝트들은 S0 로 옮겨지면서 Eden 과 S1 은 클리어 된다. 이때에도, age 값이 증가되어 옮겨진다. Survivor Space 에서 Survivor Space 로의 이동은 이동할때마다 age 값이 증가한다.
1. Young Generation 에서 계속해서 살아남으며 age 값이 증가하는 오브젝트들은 age 값이 특정값 이상이 되면 Old Generation 으로 옮겨지는데 이 단계를 Promotion 이라고 한다.
1. MinorGC 가 계속해서 반복되면, Promotion 작업도 꾸준히 발생하게 된다.
1. Promotion 작업이 계속해서 반복되면서 Old Generation 이 가득차게 되면 MajorGC 가 발생하게 된다.

### 출처
- https://jins-dev.tistory.com/entry/가비지-컬렉터Garbage-Collector-의-개념과-동작-원리 [Jins' Dev Inside]
- https://yaboong.github.io/java/2018/06/09/java-garbage-collection/ [yaboong]