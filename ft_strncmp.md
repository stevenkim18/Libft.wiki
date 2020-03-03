## int strncmp(const char *s1, const char *s2, size_t n)
문자열 s1과 문자열 s2를 길이 n까지 비교 <br>
처음 부터 비교하다가 다른 문자가 있으면 그 문자의 차이를 리턴

### 예제
~~~c
#include <stdio.h>
#include <string.h>

int main(void)
{
	int i;
	for(i = 0; i < 13; i++)
	{
		printf("%d ori = %d\n", i, strncmp("Hello World", "HelloaWorld", i));
		printf("%d cus = %d\n", i, ft_strncmp("Hello World", "HelloaWorld", i));
	}
}
~~~

### 결과
~~~
#include <stdio.h>
#include <string.h>

int main(void)
{
	int i;
	for(i = 0; i < 13; i++)
	{
		printf("%d ori = %d\n", i, strncmp("Hello World", "HelloaWorld", i));
		printf("%d cus = %d\n", i, ft_strncmp("Hello World", "HelloaWorld", i));
	}
}
~~~

#### 참고
https://modoocode.com/90