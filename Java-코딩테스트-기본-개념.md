# Java 코딩테스트 기본 개념

Java로 코딩테스트를 풀 때 자주 쓰는 기본 문법과 라이브러리 사용법을 빠르게 다시 보기 위한 문서입니다.  
문법 자체를 외우기보다, 문제 풀이에서 바로 꺼내 쓸 수 있는 형태로 정리했습니다.

---

## 1. 빠른 입력 처리

코딩테스트에서는 `Scanner`보다 보통 `BufferedReader` + `StringTokenizer` 조합을 더 많이 사용합니다.

```java
import java.io.*;
import java.util.*;

public class Main {
    public static void main(String[] args) throws Exception {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));

        int n = Integer.parseInt(br.readLine());

        StringTokenizer st = new StringTokenizer(br.readLine());
        int[] arr = new int[n];
        for (int i = 0; i < n; i++) {
            arr[i] = Integer.parseInt(st.nextToken());
        }
    }
}
```

핵심 포인트:

- 한 줄 전체 입력은 `br.readLine()`
- 공백 기준 분리는 `StringTokenizer`
- 문자열 숫자 변환은 `Integer.parseInt()`

---

## 2. 정수 <-> String 변환

문제 풀이 중 자리수 분해, 숫자 뒤집기, 문자열 비교 때문에 자주 사용합니다.

```java
int num = 1234;

String s1 = String.valueOf(num);
String s2 = Integer.toString(num);

int a = Integer.parseInt("1234");
long b = Long.parseLong("123456789");
```

문자 하나를 숫자로 바꾸는 방법:

```java
char ch = '7';
int digit = ch - '0'; // 7
```

문자열을 문자 배열처럼 다루기:

```java
String str = "12345";

for (int i = 0; i < str.length(); i++) {
    int digit = str.charAt(i) - '0';
    System.out.println(digit);
}
```

---

## 3. 문자열 처리와 StringBuilder

문자열을 반복해서 더하면 비효율적일 수 있으므로, 결과를 누적할 때는 `StringBuilder`를 많이 씁니다.

```java
StringBuilder sb = new StringBuilder();

sb.append("hello");
sb.append(" ");
sb.append("java");

System.out.println(sb.toString()); // hello java
```

문자열 뒤집기:

```java
String str = "abcde";
String reversed = new StringBuilder(str).reverse().toString();
```

출력 누적:

```java
StringBuilder sb = new StringBuilder();

for (int i = 1; i <= 5; i++) {
    sb.append(i).append('\n');
}

System.out.print(sb);
```

---

## 4. 배열 기본 사용

배열은 가장 기본적인 자료구조입니다. 정렬, 최댓값/최솟값 탐색, 누적합 등에서 자주 사용됩니다.

```java
int[] arr = {5, 2, 4, 1, 3};

Arrays.sort(arr);

System.out.println(Arrays.toString(arr)); // [1, 2, 3, 4, 5]
```

최댓값, 최솟값 구하기:

```java
int max = Integer.MIN_VALUE;
int min = Integer.MAX_VALUE;

for (int num : arr) {
    max = Math.max(max, num);
    min = Math.min(min, num);
}
```

내림차순 정렬은 `Integer[]`를 쓰는 경우가 많습니다.

```java
Integer[] nums = {5, 2, 4, 1, 3};
Arrays.sort(nums, Collections.reverseOrder());
```

---

## 5. List 사용

크기가 유동적인 자료를 다룰 때는 `ArrayList`를 가장 많이 사용합니다.

```java
List<Integer> list = new ArrayList<>();

list.add(10);
list.add(20);
list.add(30);

System.out.println(list.get(1));   // 20
System.out.println(list.size());   // 3
System.out.println(list.contains(20)); // true

list.remove(Integer.valueOf(20));
```

배열을 리스트로 바꾸기:

```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
```

주의:

- `Arrays.asList()` 결과는 크기 변경이 불가능합니다.
- `remove(1)`은 인덱스 삭제인지 값 삭제인지 구분해야 합니다.

---

## 6. List -> Array 변환

코딩테스트에서는 `List`로 모아둔 값을 마지막에 배열로 바꿔야 하는 경우가 자주 있습니다.  
이때 `객체 배열`과 `원시 타입 배열` 변환 방식이 다릅니다.

### List<String> -> String[]

```java
List<String> list = new ArrayList<>();
list.add("a");
list.add("b");

String[] arr = list.toArray(new String[0]);
```

### List<Integer> -> Integer[]

```java
List<Integer> list = Arrays.asList(1, 2, 3);
Integer[] arr = list.toArray(new Integer[0]);
```

### List<Integer> -> int[]

`List<Integer>`는 바로 `int[]`로 바꿀 수 없습니다.  
`Integer[]`와 `int[]`는 다르기 때문입니다.

```java
List<Integer> list = Arrays.asList(1, 2, 3);

int[] arr = list.stream()
        .mapToInt(Integer::intValue)
        .toArray();
```

반복문으로도 자주 변환합니다.

```java
List<Integer> list = Arrays.asList(1, 2, 3);
int[] arr = new int[list.size()];

for (int i = 0; i < list.size(); i++) {
    arr[i] = list.get(i);
}
```

핵심 포인트:

- `toArray()`는 객체 배열 변환에 사용
- `List<Integer>`를 `int[]`로 바꿀 때는 `stream()` 또는 반복문 필요
- 코테에서는 반복문 변환이 가장 직관적인 경우가 많음

---

## 7. Stack, Queue, Deque

코딩테스트에서는 `Stack`보다 `Deque`를 더 자주 권장합니다.

### Stack처럼 사용

```java
Deque<Integer> stack = new ArrayDeque<>();

stack.push(1);
stack.push(2);
stack.push(3);

System.out.println(stack.pop());  // 3
System.out.println(stack.peek()); // 2
```

### Queue처럼 사용

```java
Queue<Integer> queue = new ArrayDeque<>();

queue.offer(1);
queue.offer(2);
queue.offer(3);

System.out.println(queue.poll()); // 1
System.out.println(queue.peek()); // 2
```

활용 예시:

- DFS: 스택
- BFS: 큐
- 양쪽 삽입/삭제: 덱

---

## 8. Map 사용

빈도수 계산, 중복 체크, key-value 관리에서는 `HashMap`이 기본입니다.

```java
Map<String, Integer> map = new HashMap<>();

map.put("apple", 1);
map.put("banana", 2);
map.put("apple", map.getOrDefault("apple", 0) + 1);

System.out.println(map.get("apple")); // 2
System.out.println(map.containsKey("banana")); // true
```

빈도수 계산 패턴:

```java
String[] words = {"a", "b", "a", "c", "a", "b"};
Map<String, Integer> countMap = new HashMap<>();

for (String word : words) {
    countMap.put(word, countMap.getOrDefault(word, 0) + 1);
}
```

---

## 9. Set 사용

중복 제거 또는 방문 체크에서 많이 사용합니다.

```java
Set<Integer> set = new HashSet<>();

set.add(1);
set.add(2);
set.add(2);

System.out.println(set.size()); // 2
System.out.println(set.contains(1)); // true
```

배열 중복 제거:

```java
int[] arr = {1, 2, 2, 3, 3, 4};
Set<Integer> set = new HashSet<>();

for (int num : arr) {
    set.add(num);
}
```

---

## 10. Stream 기본 사용

코딩테스트에서는 `for`문이 더 직관적인 경우가 많지만, 간단한 변환이나 합계 계산에서는 `Stream`도 유용합니다.

문자열 배열을 정수 배열로 변환:

```java
String[] input = {"1", "2", "3", "4"};

int[] numbers = Arrays.stream(input)
        .mapToInt(Integer::parseInt)
        .toArray();
```

배열 합계:

```java
int[] arr = {1, 2, 3, 4, 5};
int sum = Arrays.stream(arr).sum();
```

리스트 정렬:

```java
List<Integer> list = Arrays.asList(5, 3, 1, 4, 2);

List<Integer> sorted = list.stream()
        .sorted()
        .toList();
```

주의:

- 코딩테스트에서는 가독성과 속도 면에서 일반 반복문이 더 유리한 경우가 많습니다.
- `Stream`은 간단한 변환 정도에만 쓰는 것이 안전합니다.

---

## 11. 자주 쓰는 정렬 패턴

2차원 배열 정렬:

```java
int[][] arr = {
        {2, 3},
        {1, 5},
        {2, 1}
};

Arrays.sort(arr, (a, b) -> {
    if (a[0] == b[0]) {
        return a[1] - b[1];
    }
    return a[0] - b[0];
});
```

객체 정렬:

```java
class Person {
    String name;
    int age;

    Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
}

List<Person> people = new ArrayList<>();
people.add(new Person("Kim", 30));
people.add(new Person("Lee", 25));

people.sort((p1, p2) -> p1.age - p2.age);
```

---

## 12. 알아두면 좋은 기본 메서드

```java
Math.max(a, b);
Math.min(a, b);
Math.abs(x);
```

```java
String str = " hello ";
str.trim();
str.substring(1, 3);
str.equals("hello");
str.split(" ");
```

```java
Arrays.fill(arr, -1);
Arrays.binarySearch(arr, 10);
```

---

## 13. 코딩테스트용으로 특히 자주 나오는 습관

- 입력은 보통 `BufferedReader` + `StringTokenizer`
- 출력은 `System.out.println()` 남발보다 `StringBuilder`
- 개수 세기는 `HashMap`
- 중복 제거는 `HashSet`
- BFS는 `Queue`
- DFS나 괄호 문제는 `Deque`를 스택처럼 사용
- 정렬은 `Arrays.sort()` 또는 `Collections.sort()`
- 문자열 숫자 변환은 `Integer.parseInt()`, `String.valueOf()`

---

## 14. 예시: 자주 섞어서 쓰는 형태

숫자들을 입력받아 정렬하고, 중복을 제거한 뒤 문자열로 출력하는 예시입니다.

```java
import java.io.*;
import java.util.*;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) throws Exception {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        int n = Integer.parseInt(br.readLine());

        StringTokenizer st = new StringTokenizer(br.readLine());
        Set<Integer> set = new HashSet<>();

        for (int i = 0; i < n; i++) {
            set.add(Integer.parseInt(st.nextToken()));
        }

        List<Integer> list = new ArrayList<>(set);
        Collections.sort(list);

        String result = list.stream()
                .map(String::valueOf)
                .collect(Collectors.joining(" "));

        System.out.println(result);
    }
}
```

이 예시 안에 들어간 개념:

- `BufferedReader`
- `StringTokenizer`
- `Integer.parseInt()`
- `HashSet`
- `ArrayList`
- `Collections.sort()`
- `Stream`
- `String` 변환

---

필요하면 다음 단계로는 `우선순위 큐`, `이분 탐색`, `누적합`, `투 포인터`, `그래프`, `DP` 같은 문제 풀이용 핵심 패턴 문서도 따로 확장하면 좋습니다.
