# 배열

> 배열은 연관된 데이터를 모아서 관리하기 위해서 사용하는 데이터 타입이다. 변수가 하나의 데이터를 저장하기 위한 것이라면 배열은 여러 개의 데이터를 저장하기 위한 것이라고 할 수 있다.

```

public class AMain4 {

	public static void main(String[] args) {
		
		int aa[] = {100, 200, 300, 400};
		
		int bb[] = new int[] {100, 200, 300};
		
		int cc[];
		cc = new int[] {100, 200};
		
		int dd[] = new int[1];
		dd[0] = 100;
		
		
		// aa[0] = 100
		// aa[1] = 200
		// aa[2] = 300
		// aa[3] = 400
		
		for(int i = 0; i < aa.length; i++) {
			System.out.println("aa[" +i+ "]" + "=" + aa[i]);
		}
		
		for(int i = 0; i < bb.length; i++) {
			System.out.println("bb[" +i+ "]" + "=" + bb[i]);
		}
		
		for(int i = 0; i < cc.length; i++) {
			System.out.println("cc[" +i+ "]" + "=" + cc[i]);
		}
		
		for(int i = 0; i < dd.length; i++) {
			System.out.printf("dd[%d] = %d\n", i, dd[i]);
		}
		
		
		
		
	}

}

```

# for-each

> for(a : b) 일 때, b의 value 값을 a에 전달함.

```
int[] engScore = new int[5]; // 5칸 (칸은 인덱스, 색인)
		

		engScore[0] = 100;
		engScore[1] = 90;
		engScore[2] = 80;
		engScore[3] = 70;
		engScore[4] = 60;

		System.out.println("4번째 학생의 점수: " + engScore[3]);

for (int i : engScore) {
			System.out.println(i);
		}
```
​

# 2차원 배열

> 2차원 배열은 배열 요소로 1차원 배열을 가지는 배열
```
		int [][] ar = new int[3][4];
		
		//Test
		//값을 세팅 이중 포문
		int num = 1;
		//행
		for(int i = 0; i <3; i++) {
			//열
			for(int j = 0; j <4; j++){
				
				ar[i][j] = num++;	
//				ar[i][j] = num;	
//				num++;
				System.out.print(ar[i][j] + "\t");
			}
			System.out.println();
		}
```


**console**


```
1	2	3	4	
5	6	7	8	
9	10	11	12
```