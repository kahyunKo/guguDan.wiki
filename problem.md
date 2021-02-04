## 추가 미션
* 요구 사항  

1. 사용자가 입력한 값에 따라 크기가 다른 구구단을 계산해 출력한다.
2. 예를 들어 사용자가 " 8, 7"과 같은 문자열을 입력하면 팔칠단을 구현한다. 2*1 부터 8*7까지 구현하는 것을 의미한다.

  
* 힌트  

사용자가 입력한 값을 문자열(String)로 받는다.
```
Scanner scanner = new Scanner(System.in);
String inputValue = scanner.nextLine();
```
사용자가 입력한 값을 쉼표 기준으로 분리한다.
```
String[] splitedValue = inputValue.split(",");
```
쉼표를 기준으로 분리한 문자열을 숫자로 변환한다.
```
int first = Integer.parseInt(splitedValue[0]);
int second = Integer.parseInt(splitedValue[1]);
```
2중으로 반복문(for 또는 while)을 실행해 곱셈 결과를 화면에 출력한다.

출처 : https://programmers.co.kr/learn/courses/16/lessons/785