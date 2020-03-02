## size_t strlen(const char *s);
문자열의 길이를 구하는 함수

### 예제
~~~c
#include <stdio.h>

int main(void)
{
	char str[] = "Hello World!";
	printf("%zu\n", ft_strlen(str));
}
~~~
### 결과
~~~
12
~~~