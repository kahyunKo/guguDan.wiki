# 2-5 구구단 출력
## 배열을 이용한 구구단 구현
* 요구사항
```
구구단 결과를 배열에 저장한 후 배열의 결과를 출력한다.
반복문을 사용해 2단과 9단에 대한 중복을 제거한다.
```
- 힌트
```
2단을 구현하기 위해 크기가 9인 배열을 생성한다.
for문을 돌면서 구구단 실행 결과를 배열에 저장한다.
배열의 크기만큼 for문을 통해 결과를 출력한다.

public class ArrayGugudan {
    public static void main(String[] args) {
        int[] result = new int[9];
        for( int i = 0; i <= result.length; i++ ) {
            //계산 결과를 배열에 저장
        }

        for( int i = 0; i <= result.length; i++ ) {
            //계산 결과를 화면에 출력
        }
    }
}
```

```
반복문 안에 반복문을 사용할 수 있다.

public class ArrayGugudan {
    public static void main(String[] args) {
        int[] result = new int[9];
        
        for( int j = 2; j < 10; j++ ) {
            // 앞 단계 실습을 참고해 반복문을 활용해 result 배열에 결과 값을 담고 출력
        }
    }
}
```

```
package guguDan;

public class ArrayGugudan {
	public static void main(String[] args) {
		
		for( int j = 2; j < 10; j++ ) {
			int[] result  = new int[9];
			for ( int i = 0; i < result.length; i++ ) {
				result[i] =  j * ( i + 1 );
			}
		
			System.out.println(j+"단 출력");
			
			for(int i = 0; i < result.length; i++ ) {
				System.out.println(result[i]);
			}
		}
	}
}
```