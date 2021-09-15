# Method

> 보통 다른언어에는 함수라는 것이 별도로 존재한다. 하지만 자바는 클래스를 떠나 존재하는 것은 있을 수 없기 때문에 자바의 함수는 따로 존재하지 않고 클래스 내에 존재한다. 자바는 이 클래스 내의 함수를 메소드라고 부른다.

​

# return

> 메소드는 들어온 입력값을 가지고 어떤 처리를 하여 적절한 리턴값을 돌려주는 블랙박스와 같다.

​

# 메소드의 구조

> public 리턴자료형 메소드명(입력자료형1 입력변수1, 입력자료형2 입력변수2, ...) { ... return 리턴값; // 리턴자료형이 void 인 경우에는 return 문이 필요없다. }

```
import java.util.Scanner;

public class FMain2 {
	// 월급을 넣으면 연봉을 구해서 '출력' 해주는 함수
	public static void calSalary(int salary) {
		System.out.println("연봉: " + salary * 12 + "원");
	}

	// 월급을 넣으면 연봉을 구해주는 함수
	public static int calSalary2(int salary) {
		return salary * 12;
	}

	public static void main(String[] args) {
		Scanner sc = new Scanner(System.in);

		calSalary(100);
		System.out.println(calSalary2(100));
		System.out.println("______________________________");
		// 부가세 구하기
		System.out.print("가격은?");
		int cost = sc.nextInt();
		System.out.println("부가세: " + calProduct(cost) + "원");
		System.out.println("______________________________");

		// 부가세 출력테스트

		System.out.print("가격: ");
		cost = sc.nextInt();
		calProductPrint(cost);
		;
		System.out.println("______________________________");
		// 중간기말 테스트

		System.out.print("중간점수: ");
		double middle = sc.nextInt();
		System.out.print("기말점수: ");
		double last = sc.nextInt();
		System.out.printf("%.2f점\n", calAvg(middle, last));
		System.out.println("______________________________");

		// 인삿말 테스트

		System.out.print("나이: ");
		int age = sc.nextInt();
		hiPrint(age);
		System.out.println("______________________________");
		System.out.println("더 큰 숫자 : " + BigNum(1, 2) );

	}

	// 상품 가격을 넣으면 부가세를 구해주는 함수
	public static int calProduct(int cost) {

		return (cost / 10);
	}

	// 상품 가격을 넣으면 부가세를 추력해주는 함수
	public static void calProductPrint(int cost) {

		System.out.println("부가세: " + cost / 10 + "원");
	}

	// test
//1.중간, 기말 점수를 넣으면 평균을 구해주는 함수(scanner)

	public static double calAvg(double middle, double last) {

		return (middle + last) / 2;
	}

//2.나이 넣으면 인사말을 출력 해주는 함수
	public static void hiPrint(int age) {
		if (age >= 10 && age < 20) {
			System.out.println("안녕");
		} else if (age >= 20 && age < 30) {
			System.out.println("안녕하세요");
		} else {
			System.out.println("안녕하십니까");
		}
	}
//10대:안녕
//20대 안녕 하세요
//그이상 안녕하십니까
	
	//숫자 2개를 넣으면 더 큰 숫자를 구해 주는 함수
	public static int BigNum(int x, int y) {
	
//		if(x < y) {
//			return y;
//		}
//		return x;
		return (x < y)? y : x;
	}

}

```

```
연봉: 1200원
1200
______________________________
가격은?100
부가세: 10원
______________________________
가격: 100
부가세: 10원
______________________________
중간점수: 10
기말점수: 10
10.00점
______________________________
나이: 15
안녕
______________________________
더 큰 숫자 : 2
```