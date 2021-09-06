# switch()

switch문은 어떤 변수의 값에 따라서 문장을 실행할 수 있도록 하는 제어문이다.

switch문에서 사용하는 키워드는 switch, case, default, break 이다.
​
***


value의 값이 1일 경우 1을 출력하고, 2일 경우는 2를 출력하고, 3일 경우는 3을 출력하고, 그 외에는 그 외의 숫자가 출력된다.
​
***


break를 제거하면 value가 1일 경우 1일 출력되고 switch문장을 빠져나가는 것이 아니라

1,2,3, 그외의숫자가 연속해서 실행된다. break문장이 있을 경우와 없을 경우를 확실하게 구분할 수 있어야 한다.


***


```
import java.util.Scanner;

public class ex11 {

	public static void main(String[] args) {

		// 키보드 입력받을 준비
		Scanner sc = new Scanner(System.in);
		// 입력을 3개 받을 것
		System.out.println("x :");
		int x = sc.nextInt();
		System.out.println("연산자 :");
		String operator = sc.next();
		System.out.println("y :");
		int y = sc.nextInt();

		// 입력한 연산자에 따른 결과를 계산해주는 프로그램
		switch (operator) {
		case "+":
			System.out.printf("%d + %d = %d",x,y, x+y);
			break;

		case "/":
			System.out.printf("%d / %d = %.2f",x,y, (double)x/y);
			break;

		case "*":
			System.out.printf("%d * %d = %d",x,y, x*y);
			break;

		case "-":
			System.out.printf("%d - %d = %d",x,y, x-y);
			break;
			
		case "%":
			System.out.println(x + " % "+ y +" = " +(x%y));
			break;

		default:
			System.out.println("제대로 입력하세요.");
			break;
		}
		// ex) + -> 1+1 = 2

	}

}

```

<console>

```
x :
11
연산자 :
%
y :
3
11 % 3 = 2

```

source:https://programmers.co.kr/learn/courses/5/lessons/119