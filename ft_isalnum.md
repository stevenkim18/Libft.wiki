## int isalnum(int c)
문자 c가 숫자 혹은 알파벳 여부 확인 함수

### 리턴
c가 숫자나 알파벳이면 1 리턴 아니면 0 리턴

### 예제
~~~c
#include <stdio.h>

int main(void)
{
	printf("%d\n", ft_isalnum('@'));
}
~~~
### 결과
~~~
0
~~~