## size_t strlcpy(char *dest, const char *src, size_t dstsize)
src포인터에 있는 문자열을 dest 포인터에 복사<br>
만약 src의 길이보다 dstsize가 작다면 dstsize - 1 만큼만 복사하고 마지막에 '\0'값을 넣음.<br>
문자열을 안전하게 복사하기 위해서 마지막에 무조건 널 값을 넣음.<br>

### 리턴
src의 길이 리턴

### 예제
~~~c
#include <stdio.h>
#include <string.h>

int main(void)
{
	char str[40];
	int i;
	for (i = 0; i < 7; i++)
	{
		printf("ori = %lu %s\n", strlcpy(str, "123456", i), str);
		printf("cus = %zu %s\n", ft_strlcpy(str, "123456", i), str);
	}
}
~~~

### 결과
~~~
ori = 6
cus = 6
ori = 6
cus = 6
ori = 6 1
cus = 6 1
ori = 6 12
cus = 6 12
ori = 6 123
cus = 6 123
ori = 6 1234
cus = 6 1234
ori = 6 12345
cus = 6 12345
~~~

#### 참고
http://blog.naver.com/i1004me2/140152740726