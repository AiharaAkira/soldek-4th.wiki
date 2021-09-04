# **if**

> 조건문은 if로 시작한다. 아래 그림을 보자. if 뒤의 괄호를 if절이라고 부르고, 중괄호가 감싸고 있는 구간을 then 절이라고 부르겠다. 조건문에서는 if 절의 값이 true일 때 then 절이 실행된다. if 절이 false이면 then 절은 실행되지 않는다.

​
# **else**

> if만으로는 좀 더 복잡한 상황을 처리하는데 부족하다.  if-else절은 if 절의 값이 true일 때 then절이 실행되고, false일 때 else절이 실행된다


````// Conditional Stmt(조건문)
// 조건문 (if)

//if(조건식){
//조건이 참일때 실행 될 문장}
public class CDMain1 {

	public static void main(String[] args) {
		
//		if문, else(둘중하나. 맞냐 아니냐)
		int age = 70;
		
		//나이가 70이상이면 "안녕하십니까"출력, 아니면 "어리시네요" 출력
		if(age >= 70) {
			System.out.println("안녕하십니까");
		}else {
			System.out.println("어리시네요.");
		}
		
		
		String msg = age >= 70 ? "안녕하십니까" : "어리시네요";
		System.out.println(msg);
		
		//나이가 홀수 10살미만, "ㅋㅋㅋ" 아니면 "ㅎㅎㅎ"
		
		int age2 = 3;
		if(age2 %2 ==1 && age2 < 10) {
			System.out.println("홀수이면서 10살 미만");
		}else {
			System.out.println("Else");
		}
		
		//나이가 1살 초과 5살 미만이면 "ㅎㅅㅎ" 출력
		if(age2 > 1 && age2 < 5) {
			System.out.println("1살 초과 5살미만");
		}
		
	}

}


