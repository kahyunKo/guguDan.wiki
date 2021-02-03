## 2-1 구구단 구현
* 변수, 데이터 타입, 반복문, 조건문
* 개발 환경 구축


```
라인 복사 단축키 : ctrl + alt + 아래/위 화살표
```

```
package guguDan;

public class Gugudan {
	public static void main(String[] args) {
		//2단
		System.out.println("2단");
		for(int i=1; i<=9; i++) {
			System.out.println("2 * " + i + " = " + 2*i);
		}
		
		//3단
		System.out.println("3단");
		for(int i=1; i<=9; i++) {
			System.out.println("3 * " + i + " = " + 3*i);
		}
	}
}
```