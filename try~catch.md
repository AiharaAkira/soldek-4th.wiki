# Exception

> 예외(Exception)란 프로그램을 만든 프로그래머가 상정한 정상적인 처리에서 벗어나는 경우에 이를 처리하기 위한 방법이다. 

​

# try~catch

> try { ... } catch(예외1) { ... } catch(예외2) { ... ... }


```
import java.util.Scanner;

public class EHMain2 {

	public static void main(String[] args) {

		Scanner sc = new Scanner(System.in);
		System.out.println("x : ");
		int x = sc.nextInt();
		System.out.println("y : ");
		int y = sc.nextInt();
		try {
			System.out.println(x / y);

			int[] ar = { 10, 20 };
			System.out.println(" 배열 몇 번?");
			int i = sc.nextInt();
			System.out.println(ar[i]);
		} catch (Exception e) {
			System.out.println("오류 발생");
			e.printStackTrace(); // 개발자 확인용
		}
//		try {
//			System.out.println(x / y);
//			
//			int [] ar = {10, 20};
//			System.out.println(" 배열 몇 번?");
//			int i = sc.nextInt();
//			System.out.println(ar[i]);
//		} catch (ArrayIndexOutOfBoundsException e) {
//			System.out.println("0이나 1중에 입력 해주세요");
//			e.printStackTrace(); // 개발자 확인용
//		}catch (Exception e) {
//			System.out.println("0이외 수로 나누어 주세요");
//			e.printStackTrace();
//		}

	}

}
```

```
x : 
1
y : 
0
오류 발생
java.lang.ArithmeticException: / by zero
	at EHMain2.main(EHMain2.java:13)

```