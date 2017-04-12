### 람다의 특징
* 익명 : 보통의 메서드와 달리 이름이 없으므로 익명이라 표현이 된다.
* 함수 : 람다는 메서드처럼 특정 클래스에 종속되어 있지 않으므로 함수라 부른다.
* 전달 : 람다 표현식을 메서드 인수로 전달하거나 변수로 저장이 가능하다.

---
### 람다 사용 예제
* 기존의 정렬 예제코드
```java
	public void exam01() {
		Comparator<Apple> byWeight = new Comparator<Apple>() {
			@Override
			public int compare(Apple o1, Apple o2) {
				return o1.getWeight().compareTo(o2.getWeight());
			}
		};
	}
```
* 위 예제에서 Apple의 경우 weight의 경우 Integer를 반환한다.

* 아래는 람다를 사용한 예제 코드
```java
	Comparator<Apple> byWeight = (Apple a1, Apple a2) -> a1.getPrice().compareTo(a2.getWeight());
```

---
### 람다 표현식
* 형식은 다음과 같다.
	* (Apple a1, Apple a2) : **파라미터 리스트**
	* -> : **화살표**
	* a1.getPrice().compareTo(a2.getWeight()); : **람다의 바디**
* 파라미터 리스트 : 전달인자 부분
* 화살표 : 파라미터 리스트와 바디를 구분하는 구분자
* 람다의 바디 : 람다의 반환값에 해당하는 표현식
* 람다의 기본 문법은 다음과 같다.
	* (parameters) -> expression
	* (parameters) -> { statements; }

---
### 자바의 람다 표현식 (예제)
```java
//1
(String s) -> s.length();

//2
(Apple a) -> a.getWeight() > 150

//3
(int x, int y) -> {
System.out.println("Result : ");
System.out.println(x+y);
}

//4
() -> 42

//5
(Apple a1, Apple a2) -> a1.getPrice().compareTo(a2.getWeight());
```

---
### 람다의 사용조건
* 람다식은 아무곳에서 사용이 안되고, **함수형 인터페이스** 문맥에서 사용이 가능하다.

---
### 함수형 인터페이스
* 함수형 인터페이스는 하나의 추상 메서드를 지정하는 인터페이스다.
* 함수형 인터페이스의 예제는 아래의 코드를 참고하자.

```java
public interface Comparator<T> {
	int compare(T o1, T o2);
}

public interface Runnable {
	void run();
}
```

* 람다 표현식으로는 함수형 인터페이스의 추상 메서드 구현을 직접 전달할 수 있으므로 **전체 표현식을 함수형 인터페이스의 인스턴스로 취급**할 수 있다.
* 아래는 익명 내부 클래스로 구현한 것과 람다로 구현한 것을 예제로 하는 코드이다.

```java
Runnable r1 = new Runnable() {
	public void run() {
    	System.out.printlb("Hello World");
    }
}

Runnable r2 = () -> System.out.println("Hello World");
```


---
### 함수 디스크립터
* 함수형 인터페이스의 추상 메서드 시그니쳐는 람다 표현식의 시그니처를 가리킨다.
* **메서드 시그니처** 는 메서드의 특성과 이름, 전달인자, 반환값의 데이터 타입을 표현한 형태를 가리킨다.
* **함수 디스크립터** 란 람다 표현식의 시그니처를 서술하는 메서드를 가리킨다.
* 즉 함수 디스크립터는 메서드 시그니처를 람다 표현식 형태로 표현한 것을 가리킨다.
	*  boolean test(T t)가 메서드 시그니처라면 함수 디스크립터로 표현을 하면 T->boolean 이라 할 수 있다.

---
### @FunctionalInterface
* 이 어노테이션은 해당 인터페이스가 함수형 인터페이스라는 것을 나타낸다.
* 위에서 확인한것 처럼 함수형 인터페이스는 하나의 추상 메서드만을 소유할 수 있다. (단 Default Method 예외)
* 아래 코드는 예제이다.

```java
@FunctionalInterface
public interface FunctionalInterfaceTest {
	public void show();
	default public void display() {
		System.out.println("Default method call : Interface can have body");
	}
}
```
* 즉 쉽게 기존에 인터페이스에 단 하나의 추상 메서드를 가진 인터페이스를 함수형 인터페이스라고 하는 것이다.
* 이 어노테이션은 아래와 같은 상황에서 유용하게 사용할 수 있다.
  1. 추상 메서드가 한 개인 인터페이스에서 개발자 A는 다른 곳에서 람다식으로 구현을 하였다.
  2. 시간이 지나서 다른 개발자 B는 1의 인터페이스를 수정할 일이 생겼고, 추가로 추상 메서드를 추가하려 하였다.
  3. 인터페이스에는 추상 메서드의 개수를 제한하는 방법은 없으므로 다른 곳에 람다식이 있는 것을 모르고 추가하였을 때 문제가 발생한다.
  4. 개발자 B는 다른 곳의 람다식을 모른체 추상 메서드를 추가하였는데 다른 곳에서 에러가 발생하게 된다면 이것으로 인해 문제가 생길 수 있다.
  5. 그래서 이런 것을 막기 위해 해당 어노테이션이 존재한다.


---
### 람다의 활용 : 실행 어라운드(Excute Around Pattern)
* 실행 어라운드 패턴은 자원처리(DB의 파일처리 등)에 사용하는 순환 패턴(Recurrent Pattern)은 자원을 열고, 처리한 다음에 자원을 닫는 순서로 이뤄지는데, 설정과 정리 과정 사이에 실제 작업이 들어가 있는 형태를 가리킨다.
* 아래는 예제코드이다.

```java
@FunctionalInterface
public interface BufferedReaderProcessor {
	public String process(BufferedReader b) throws IOException;
}

public class Example03 {
	public static void main(String [] args) throws IOException {
		String result = processFileLimited();
        System.out.println(result);

        System.out.println("---");

		String oneLine = processFile((BufferedReader b) -> b.readLine());
		System.out.println(oneLine);

		String twoLines = processFile((BufferedReader b) -> b.readLine() + b.readLine());
		System.out.println(twoLines);
	}

//Non use Lambda
public static String processFileLimited() throws IOException {
	try (BufferedReader br =
		new BufferedReader(new FileReader("StudyJava8/src/lambdasinaction/chap3/data.txt")))
		{ return br.readLine(); }
}

//Use Lambda
public static String processFile(BufferedReaderProcessor p) throws IOException {
	try(BufferedReader br =
    new BufferedReader(new FileReader("StudyJava8/src/lambdasinaction/chap3/data.txt")))
    { return p.process(br); }
}

}
```
