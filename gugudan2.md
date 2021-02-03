## 2-3, 2-4 구구단 구현

* 값을 입력받는 방법
```
import.java.util.Scanner;

변수명 : number
Scanner scanner = new Scanner(System.in);
int number = scanner.nextInt();
```

* 요구사항
```
* 입력받은 값에 해당하는 단을 출력
* 입력받은 값이 2 이하, 9 이상일 경우 '2 이상, 9 이하의 값만 입력할 수 있습니다.' 출력
```
* while문을 이용할 경우
```
//6단 출력
int i = 1;
while( i < 10 ) {
    System.out.println( 6 * i );
    i = i + 1;
}
```


* for문 이용
```
package guguDan;
import java.util.Scanner;

public class Gugudan {
	public static void main(String[] args) {
		System.out.println("구구단 중 출력할 단은?");
		Scanner scanner = new Scanner(System.in);
		int number = scanner.nextInt();
		System.out.println("number : " + number);
		
		if( number < 2 ) {
			System.out.println("2 이상, 9 이하의 값만 입력할 수 있습니다.");
		} else if ( number > 9 ) {
			System.out.println("2 이상, 9 이하의 값만 입력할 수 있습니다.");
		} else {
			for( int i = 1; i <= 9; i++ ) {
				int result = i*number;
				System.out.println(number + " * " + i + " = " + result );
			}
		}
	}
}

```
