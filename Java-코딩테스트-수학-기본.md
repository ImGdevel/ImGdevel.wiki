# Java 코딩테스트 수학 기본

Java 코딩테스트에서 자주 나오는 수학 개념들을 빠르게 다시 보기 위한 문서입니다.  
공식을 길게 설명하기보다, 문제 풀이에서 바로 쓸 수 있는 코드와 핵심 포인트 위주로 정리했습니다.

---

## 1. 약수 구하기

어떤 수 `n`의 약수는 보통 `1`부터 `sqrt(n)`까지만 확인하면 됩니다.  
`i`가 약수라면 `n / i`도 약수이기 때문입니다.

```java
int n = 36;
List<Integer> divisors = new ArrayList<>();

for (int i = 1; i * i <= n; i++) {
    if (n % i == 0) {
        divisors.add(i);

        if (i != n / i) {
            divisors.add(n / i);
        }
    }
}

Collections.sort(divisors);
System.out.println(divisors); // [1, 2, 3, 4, 6, 9, 12, 18, 36]
```

핵심 포인트:

- 약수 전부를 구할 때는 `i * i <= n`까지만 순회
- 제곱수는 `i`와 `n / i`가 같을 수 있으므로 중복 처리 필요

---

## 2. 약수 개수 구하기

```java
int n = 36;
int count = 0;

for (int i = 1; i * i <= n; i++) {
    if (n % i == 0) {
        count++;
        if (i != n / i) {
            count++;
        }
    }
}

System.out.println(count); // 9
```

---

## 3. 최대공약수 GCD

코테에서는 유클리드 호제법을 가장 많이 씁니다.

```java
public static int gcd(int a, int b) {
    while (b != 0) {
        int temp = a % b;
        a = b;
        b = temp;
    }
    return a;
}
```

사용 예시:

```java
int a = 12;
int b = 18;

System.out.println(gcd(a, b)); // 6
```

재귀 버전:

```java
public static int gcd(int a, int b) {
    if (b == 0) {
        return a;
    }
    return gcd(b, a % b);
}
```

핵심 포인트:

- `gcd(a, b) = gcd(b, a % b)`
- 분수 약분, 배열 원소들의 공약수 문제, 수학 규칙 문제에서 자주 나옴

---

## 4. 최소공배수 LCM

최소공배수는 최대공약수를 이용해 구하는 경우가 대부분입니다.

```java
public static int gcd(int a, int b) {
    while (b != 0) {
        int temp = a % b;
        a = b;
        b = temp;
    }
    return a;
}

public static int lcm(int a, int b) {
    return a / gcd(a, b) * b;
}
```

사용 예시:

```java
System.out.println(lcm(12, 18)); // 36
```

주의:

- `a * b / gcd(a, b)` 형태는 오버플로우 위험이 있으므로 `a / gcd(a, b) * b`가 더 안전합니다.

---

## 5. 여러 수의 GCD / LCM

배열 전체의 GCD나 LCM이 필요한 문제도 자주 나옵니다.

```java
int[] arr = {24, 36, 48};
int result = arr[0];

for (int i = 1; i < arr.length; i++) {
    result = gcd(result, arr[i]);
}

System.out.println(result); // 12
```

LCM도 같은 방식으로 누적하면 됩니다.

```java
int[] arr = {4, 6, 8};
int result = arr[0];

for (int i = 1; i < arr.length; i++) {
    result = lcm(result, arr[i]);
}

System.out.println(result); // 24
```

---

## 6. 소수 판별

어떤 수가 소수인지 판별할 때도 `sqrt(n)`까지만 검사하면 됩니다.

```java
public static boolean isPrime(int n) {
    if (n < 2) {
        return false;
    }

    for (int i = 2; i * i <= n; i++) {
        if (n % i == 0) {
            return false;
        }
    }
    return true;
}
```

사용 예시:

```java
System.out.println(isPrime(2));  // true
System.out.println(isPrime(17)); // true
System.out.println(isPrime(18)); // false
```

핵심 포인트:

- `1`은 소수가 아님
- 큰 수를 여러 번 판별해야 하면 단순 판별보다 체가 더 유리할 수 있음

---

## 7. 에라토스테네스의 체

`1`부터 `n`까지 소수를 한 번에 구할 때 가장 자주 쓰는 방식입니다.

```java
int n = 30;
boolean[] isPrime = new boolean[n + 1];
Arrays.fill(isPrime, true);

isPrime[0] = false;
isPrime[1] = false;

for (int i = 2; i * i <= n; i++) {
    if (isPrime[i]) {
        for (int j = i * i; j <= n; j += i) {
            isPrime[j] = false;
        }
    }
}

for (int i = 2; i <= n; i++) {
    if (isPrime[i]) {
        System.out.print(i + " ");
    }
}
// 2 3 5 7 11 13 17 19 23 29
```

핵심 포인트:

- 배수 제거는 보통 `i * i`부터 시작
- 이미 작은 소수에서 걸러진 값은 다시 볼 필요가 없음
- 여러 개의 소수 관련 질의를 처리할 때 매우 유용

---

## 8. 소인수분해

소인수분해도 빈출입니다.  
특히 약수 개수, 약수 합, 수의 성질을 묻는 문제에서 자주 나옵니다.

```java
int n = 72;
Map<Integer, Integer> primeFactors = new HashMap<>();

for (int i = 2; i * i <= n; i++) {
    while (n % i == 0) {
        primeFactors.put(i, primeFactors.getOrDefault(i, 0) + 1);
        n /= i;
    }
}

if (n > 1) {
    primeFactors.put(n, primeFactors.getOrDefault(n, 0) + 1);
}

System.out.println(primeFactors); // {2=3, 3=2}
```

---

## 9. 거듭제곱

간단한 제곱은 반복문이나 `Math.pow()`로 처리할 수 있습니다.

```java
int result = (int) Math.pow(2, 10);
System.out.println(result); // 1024
```

주의:

- `Math.pow()`는 `double`을 반환하므로 정수 계산에서는 형변환에 주의
- 큰 수 정수 연산 문제에서는 직접 구현한 빠른 거듭제곱이 더 안전함

---

## 10. 빠른 거듭제곱

지수를 절반씩 줄이면서 계산하면 훨씬 빠르게 처리할 수 있습니다.

```java
public static long power(long a, long b) {
    long result = 1;

    while (b > 0) {
        if ((b & 1) == 1) {
            result *= a;
        }
        a *= a;
        b /= 2;
    }

    return result;
}
```

사용 예시:

```java
System.out.println(power(2, 10)); // 1024
```

---

## 11. 모듈러 연산

큰 수 문제에서는 `%` 연산이 거의 항상 같이 나옵니다.

```java
int mod = 1_000_000_007;

long a = 1_000_000_000L;
long b = 1_000_000_000L;

long result = (a * b) % mod;
```

자주 쓰는 성질:

- `(a + b) % mod = ((a % mod) + (b % mod)) % mod`
- `(a * b) % mod = ((a % mod) * (b % mod)) % mod`

---

## 12. 모듈러 빠른 거듭제곱

`a^b % mod` 형태는 매우 자주 나옵니다.

```java
public static long modPow(long a, long b, long mod) {
    long result = 1;
    a %= mod;

    while (b > 0) {
        if ((b & 1) == 1) {
            result = (result * a) % mod;
        }
        a = (a * a) % mod;
        b /= 2;
    }

    return result;
}
```

사용 예시:

```java
System.out.println(modPow(2, 10, 1_000_000_007)); // 1024
```

---

## 13. 자주 쓰는 팁

- 약수, 소수 판별은 보통 `sqrt(n)`까지만 확인
- `gcd`는 유클리드 호제법으로 외워두기
- `lcm`은 `a / gcd(a, b) * b`
- 소수를 여러 번 판별하면 `에라토스테네스의 체` 고려
- 큰 수 거듭제곱은 `빠른 거듭제곱`
- 큰 수 문제는 `long`과 `% mod`를 먼저 의심

---

## 14. 예시: GCD와 약수 함께 쓰기

두 수의 최대공약수를 구한 뒤, 그 최대공약수의 약수를 모두 출력하는 예시입니다.

```java
import java.util.*;

public class Main {
    public static int gcd(int a, int b) {
        while (b != 0) {
            int temp = a % b;
            a = b;
            b = temp;
        }
        return a;
    }

    public static void main(String[] args) {
        int a = 24;
        int b = 36;
        int g = gcd(a, b);

        List<Integer> divisors = new ArrayList<>();

        for (int i = 1; i * i <= g; i++) {
            if (g % i == 0) {
                divisors.add(i);
                if (i != g / i) {
                    divisors.add(g / i);
                }
            }
        }

        Collections.sort(divisors);
        System.out.println(divisors); // [1, 2, 3, 6]
    }
}
```

---

필요하면 다음 단계로는 `조합/순열`, `팩토리얼`, `이항계수`, `확률`, `기하`, `행렬`, `피보나치와 점화식` 같은 수학 파트도 따로 확장할 수 있습니다.
