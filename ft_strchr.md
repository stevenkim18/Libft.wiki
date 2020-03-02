## char *strchr(char *s, int c)
문자열 s 중 문자 c가 있으면 그 c의 위치를 리턴하는 함수<br>
c가 없으면 널 리턴

### 예제
~~~c

#include <stdio.h>
#include <string.h>

int main()
{
	char str[] = "This is a sample string";
	char* pch;

  	pch = strchr(str, 's');

  	while (pch != NULL)
	{
    		printf("ori found at %ld pch = %s\n", pch - str, pch);
    		pch = strchr(pch + 1, 's');
	}
	char* pch2;

  	pch2 = ft_strchr(str, 's');

  	while (pch2 != NULL)
	{
    		printf("cus found at %ld pch2 = %s\n", pch2 - str, pch2);
    		pch2 = ft_strchr(pch2 + 1, 's');
	}
}
~~~

### 결과
~~~
ori found at 3 pch = s is a sample string
ori found at 6 pch = s a sample string
ori found at 10 pch = sample string
ori found at 17 pch = string
cus found at 3 pch2 = s is a sample string
cus found at 6 pch2 = s a sample string
cus found at 10 pch2 = sample string
cus found at 17 pch2 = string
~~~

#### 참고
https://dojang.io/mod/page/view.php?id=369 <br>
https://modoocode.com/93