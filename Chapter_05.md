## Chapter 05 스트림 활용
### 용어 정리 및 개념 정리
---

### 5장의 요약 
* 이번 5장은 Stream API가 지원하는 다양한 연산을 알아보는 장이다. 
* 필터링과 슬라이싱, 매칭, 검색, 리듀싱, 특정 범위의 숫자와 같은 숫자 스트림 사용, 다중 소스로부터 스트림 만들기, 무한 스트림을 다룬다.

---
### 필터링과 슬라이싱
* **filter**메서드는 **Predicate**(참거짓을 반환하는 함수)를 인수로 받아서 일치하는 요소를 포함하는 스트림을 반환한다.
* 쉽게 필터를 걸고 그에 맞는 조건만 색출한다 생각하면 된다.
* 아래는 필터링 예제 코드다.

```java
List<Dish> vegetarianMenu = getDishList().stream()
				.filter(Dish::isVegetarian)
				.collect(toList());
		
		for(Dish d : vegetarianMenu) {
			System.out.println("vegetarianMenu = " + d.getName() );
		}
```

---
### 고유 요소 필터링
* 스트림에서는 다음과 같이 중복된 값을 제거하는 **distinct** 함수를 지원한다.
* 아래 코드는 사용 예제이다.

```java
List<Integer> numbers = Arrays.asList(1,2,1,3,3,2,4);
		numbers.stream()
			.filter(i -> i % 2 == 0)
			.distinct()
			.forEach(System.out::println);
```


---
### 스트림 축소
* 스트림의 갯수를 줄일 때는 **limit** 함수를 사용하면 된다. 
* 아래 코드는 사용 예제이다.

```java
List<Integer> numbers = Arrays.asList(1,2,3,4,5,6,7,8);
		numbers.stream()
			.limit(3)
			.forEach(System.out::println);
```

---
### 요소 건너뛰기

* 스트림에서 요소를 건너뛰어야 할 때를 위해 **skip**함수를 지원한다.
* 아래 코드는 사용 예제이다.


```java
List<Integer> numbers = Arrays.asList(1,2,3,4,5,6,7,8);
		numbers.stream()
			.skip(3)
			.forEach(System.out::println);
```

---
### 매핑
* 스트림에서 특정 데이터를 선택하는 API는**map** 과 **flatMap**이 있다.
* 매핑은 기존의 값을 고치는 개념보다는 새로운 버전을 만든다는 개념에 가깝다.


---
### 스트림의 각 요소에 함수 적용하기
* 스트림에서 매핑을 통해 기존의 값에서 필요한 부분을 선택하여 새롭게 만들 수 있다.
* 아래는 Dish 리스트에서 음식의 이름만 추출하는 예제이다.

```java
public static void exam05() {
		List<String> menuStr = getDishList().stream()
				.map(Dish::getName)
				.collect(toList());
		
		for(String name : menuStr) {
			System.out.println("menu = " + name);
		}
	}
	
	public static List<Dish> getDishList() {
		List<Dish> menu = Arrays.asList(
				new Dish("pork", false, 800, Type.MEAT),
				new Dish("beef", false, 800, Type.MEAT),
				new Dish("chicken", false, 800, Type.MEAT),
				new Dish("french", false, 800, Type.MEAT),
				new Dish("rice", true, 800, Type.MEAT),
				new Dish("season", false, 800, Type.MEAT),
				new Dish("pizza", true, 550, Type.MEAT),
				new Dish("prawns", false, 300, Type.FISH),
				new Dish("salmon", false, 450, Type.FISH)
				);
		return menu;
	}
```
* 이와같이 List<Dish> 에서 List<String> 으로 결과물이 변환되었음을 확인할 수 있다.
* 만약 위의 예제에서 요리들의 문자 길이를 얻고 싶다면 다음과 같이 사용하여 결과를 도출할 수 있다.

```java
getDishList().stream()
				.map(Dish::getName)
				.map(String::length)
				.forEach(System.out::println);
```


--- 
### 스트림 평면화
* 위의 예제에서는 길이를 반환하였는데 이번엔 각 문자열 리스트에서 **고유 문자**로 이루어진 리스트를 반환하는 것을 진행해본다.
* 그 전에 먼저 String 배열 안에 두개의 String 요소가 있는 코드를 본다. 

```java
List<String> strList = Arrays.asList("Hello", "World");
```
* 원하는 결과물은 [(H),(e),(l),(o),(W),(r),(d)] 인데 이것을 만드려면 어떻게 해야 하는지를 알아보자.
* 이렇게 코드를 작성해볼 수도 있을 것이다. 

```java
List<String> words = Arrays.asList("Hello", "World");
		words.stream()
		  .map(word -> word.split(""))
		  .distinct()
		  .collect(toList());ava
```
* 이 코드를 보면 뭔가 문제가 있다는 것을 느낄 수 있다.
* 먼저 코드를 출력하기 위해 다음과 같이 `List<String> resultList = words.stream()...` 를 수행하면 다음과 같은 에러를 볼 수 있다. 
* **`Type mismatch: cannot convert from List<String[]> to List<String>`**
* 즉 우리가 원한 것은 `List<String>` 형태였는데 결과물은 `List<String[]>`이 나온 것이다.
* 이것을 좀 더 자세하게 파보기 위해 아래의 코드와 결과물을 참고하자.

```java
for(String str : words) {
	System.out.println("str = " + str.split("") );
}

//Result
//str = [Ljava.lang.String;@7852e922
//str = [Ljava.lang.String;@4e25154f


for(String str : strList) {
	System.out.println("str = " + str.split("").getClass().getTypeName() );
}

//Result
//str = java.lang.String[]
//str = java.lang.String[]

for(int i =0; i<strList.size(); i++) {
	System.out.println("i = " + strList.get(i).split("")[0] );
}

//Result
//i = H
//i = W
```
* 이것을 아래와 같이 타입을 체크해보면 String 배열로 온다는 것을 알 수 있다.
* 즉 결론적으로 처음에 선언한 **strList**의 경우 { [(H),(e),(l),(l),(o)], [(W),(o),(r),(l),(d)] } 로 생성됨을 알 수 있다.
* 이런 문제를 해결하기 위해서는 **map**이 아닌 **flatMap**이라는 것을 사용하면 된다.
* 아래 코드는 정상적인 결과물 코드이다.

```java
List<String> words = Arrays.asList("Hello", "World");
		List<String> resultList = words.stream()
			.map(w -> w.split(""))
			.flatMap(Arrays::stream)
			.distinct()
			.collect(toList());
			
for(String str : resultList) {
	System.out.println("str = " + str);
}

//result
str = H
str = e
str = l
str = o
str = W
str = r
str = d
```
* **flatMap**은 데이터베이스의 join연산과 유사하며, 두 개의 컨테이너 객체를 하나로 묶는 것과 같다고 할 수 있다.
