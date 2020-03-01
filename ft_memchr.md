## void *memchr(void *s, int c, size_t n);
포인터 s가 가르키는 값들 중에서 문자 c와 같으면 그 자리의 포인터를 리턴

### 예제
~~~c
#include <stdio.h>
#include <string.h>

int main(void)
{
	char str[] = "Example string";
	printf("ori : %s\n", (char*)memchr(str, 'p', strlen(str)));
	printf("cus : %s\n", (char*)ft_memchr(str, 'p', strlen(str)));
}
~~~

### 결과
~~~
ori : ple string
cus : ple string
~~~

#### 참고
https://modoocode.com/92