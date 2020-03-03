## int isdigit(int c)
문자가 숫자 인지 판별하는 함수

### 리턴
숫자일때는 1, 아닐때는 0 리턴

### 예제
~~~c
#include <stdio.h>
#include <ctype.h>

int main(void)
{
	int i;
	for (i = '0'; i < '9' + 1; i++)
	{
		printf("%c ori = %d cus = %d\n", i, isdigit(i), ft_isdigit(i));
	}
}
~~~

### 결과
~~~
0 ori = 1 cus = 1
1 ori = 1 cus = 1
2 ori = 1 cus = 1
3 ori = 1 cus = 1
4 ori = 1 cus = 1
5 ori = 1 cus = 1
6 ori = 1 cus = 1
7 ori = 1 cus = 1
8 ori = 1 cus = 1
9 ori = 1 cus = 1
~~~