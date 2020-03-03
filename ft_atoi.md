## int atoi(const char *str)
문자열로 표현된 정수를 int 형으로 리턴 하는 함수 <br>
문자열에는 연속 되는 숫자만 인식 한다 ex) "123aba123" --> 123 <br>
단 예외가 있다 
1. 숫자가 오기 전에 공백이 올 수 있음 ex) "   123" <br>
2. 숫자 앞에 부호 한개가 올 수 있음 ex) "  -123" <br>
그 외의 경우는 모두 0으로 처리

### 예제
~~~c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
	printf("ori %d\n", atoi("0"));
	printf("cus %d\n", ft_atoi("0"));

	printf("ori %d\n", atoi("        -123  123"));
	printf("cus %d\n", ft_atoi("        -123  123"));

	printf("ori %d\n", atoi("        +123  123"));
	printf("cus %d\n", ft_atoi("        +123  123"));

	printf("ori %d\n", atoi("         ---123"));
	printf("cus %d\n", ft_atoi("        ---123"));

	printf("ori %d\n", atoi(""));
	printf("cus %d\n", ft_atoi(""));

	printf("ori %d\n", atoi("2147483647"));
	printf("cus %d\n", ft_atoi("2147483647"));
}
~~~

### 결과
~~~
ori 0
cus 0
ori -123
cus -123
ori 123
cus 123
ori 0
cus 0
ori 0
cus 0
ori 2147483647
cus 2147483647
~~~