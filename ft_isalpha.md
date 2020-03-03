## int isalpha(int c)
문자 c가 알파벳인지 확인하는 함수 <br>

### 리턴
알파벳 일때는 1을 아닐 때는 0을 리턴

### 예제
~~~c
#include <stdio.h>
#include <ctype.h>

int main(void)
{
	printf("A ori = %d, cus = %d\n", isalpha('A'), ft_isalpha('A'));
	printf("a ori = %d, cus = %d\n", isalpha('a'), ft_isalpha('a'));
	printf("b ori = %d, cus = %d\n", isalpha('b'), ft_isalpha('b'));
	printf("' ' ori = %d, cus = %d\n", isalpha(' '), ft_isalpha(' '));
	printf("1 ori = %d, cus = %d\n", isalpha('1'), ft_isalpha('1'));
	printf("@ ori = %d, cus = %d\n", isalpha('@'), ft_isalpha('@'));
}
~~~

### 결과
~~~
A ori = 1, cus = 1
a ori = 1, cus = 1
b ori = 1, cus = 1
' ' ori = 0, cus = 0
1 ori = 0, cus = 0
@ ori = 0, cus = 0
~~~