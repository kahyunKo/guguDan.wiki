## 2-7 클래스를 이용한 구구단 구현
### 새로운 클래스를 추가해 구구단을 구현
* 요구사항
```
main() 메소드는 프로그램을 시작하는 역할을 한다.
프로그램을 시작하는 클래스와 구구단을 구현하는 클래스를 분리한다.
```
* ClassGugudan
```
package guguDan;

public class ClassGugudan {
	
	public static int[] calculate(int times) {
		int[] result = new int[9];
		for(int i = 0; i < result.length; i++ ) {
			result[i] = times *(i+1);
		}
		return result;
	}
	
	public static void print(int[] result) {
		for( int i = 0; i < result.length; i++ ) {
			System.out.println(result[i]);
		}         
	}
}
```

* GugudanMain 

```
package guguDan;

public class GugudanMain {
	public static void main(String[] args) {
		for(int i = 2; i < 10; i++ ) {
			int[] result = ClassGugudan.calculate(i);
			ClassGugudan.print(result);
		}
	}
}
```