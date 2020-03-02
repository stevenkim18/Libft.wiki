## char *strrchr(char *s, int c);
문자열 s중에서 가장 마지막에 나오는 문자 c의 위치를 리턴 <br>
문자 c가 없으면 널 값 리턴

### 예제
~~~c
#include <stdio.h>
#include <string.h>

int main() 
{
    char str[] = "This is a sample string";
    char* pch;

    pch = ft_strrchr(str, 's');
    printf("Last occurence of 's' found at %ld \n", pch - str + 1);
}
~~~

### 결과
~~~
Last occurence of 's' found at 18
~~~

#### 참고
https://modoocode.com/96