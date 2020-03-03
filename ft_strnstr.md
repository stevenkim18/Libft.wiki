## char *strnstr(const char *haystack, const char *neddle, size_t len);
문자열 검색 함수 <br>
문자열 haystack 중에서 문자열 neddle 이 있으면 그 첫번쨰 위치를 리턴 <br>
문자열 neddle이 빈 값이면 haystack을 리턴 <br>
검색되는 값이 없으면 널 리턴

### 예제
~~~c
#include <stdio.h>
#include <string.h>

int main(void)
{
	int i;
	for (i = 0; i < 13; i++)
	{
		printf("ori %d %s\n", i, strnstr("Hello World!", "lo", i));
		printf("cus %d %s\n", i, ft_strnstr("Hello World!", "lo", i));
	}

}
~~~
### 결과
~~~
ori 0 (null)
cus 0 (null)
ori 1 (null)
cus 1 (null)
ori 2 (null)
cus 2 (null)
ori 3 (null)
cus 3 (null)
ori 4 (null)
cus 4 (null)
ori 5 lo World!
cus 5 lo World!
ori 6 lo World!
cus 6 lo World!
ori 7 lo World!
cus 7 lo World!
ori 8 lo World!
cus 8 lo World!
ori 9 lo World!
cus 9 lo World!
ori 10 lo World!
cus 10 lo World!
ori 11 lo World!
cus 11 lo World!
ori 12 lo World!
cus 12 lo World!
~~~
