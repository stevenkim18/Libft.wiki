## int memcmp(const void *s1, const void *s2, size_t n);
s1이 가리키는 문자열과 s2가 가리키는 문자열을 비교 다른 문자가 있으면 s1에서 s2를 뺀 값 리턴, 없으면 0 리턴

### 예제
~~~c
#include <stdio.h>
#include <string.h>

int main(void)
{
	char str[] = "Hello World!";
	char str2[] = "HelloaWorld!";

	int i;
	for (i = 0; i < (int)strlen(str); i++)
	{
		printf("ori %d %d\n", i, memcmp(str, str2, i));
		printf("cus    %d\n", ft_memcmp(str, str2, i));
	}

}
~~~
### 결과
~~~
ori 0 0
cus    0
ori 1 0
cus    0
ori 2 0
cus    0
ori 3 0
cus    0
ori 4 0
cus    0
ori 5 0
cus    0
ori 6 -65
cus    -65
ori 7 -65
cus    -65
ori 8 -65
cus    -65
ori 9 -65
cus    -65
ori 10 -65
cus    -65
ori 11 -65
cus    -65
~~~

#### 참고
https://modoocode.com/84