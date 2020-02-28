## void *memccpy(void *dest, const void *src, int c, size_t n);
src 포인터에 있는 값을 dest에 길이 n 만큼 복사함.<br>
단. src의 값 중에 c와 같다면 c까지 복사하고 다음 포인터를 리턴, c와 같은 값이 없으면 NULL 리턴

### 예제
~~~c
#include <stdio.h>
#include <string.h>

int main(void)
{
	char str[] = "Hello World!";
	char dest[40];
	printf("ori %s\n", memccpy(dest, str, 'c', 12));
	printf("%s\n", dest);
	char str2[] = "Hello World!";
	char dest2[40];
	printf("cus %s\n", ft_memccpy(dest2, str2, 'c', 12));
	printf("%s\n", dest2);
}
~~~

### 결과
~~~
ori (null)
Hello World!
cus (null)
Hello World!
~~~

#### 참고
https://www.it-note.kr/66