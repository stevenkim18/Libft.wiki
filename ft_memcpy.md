## void *memcpy(void *dest, const void *src, size_t n)
dest 포인터에 src 포인터를 길이 n 만큼 복사

### 예시
~~~c
#include <stdio.h>
#include <string.h>

int main() 
{
    char str1[] = "Sample string";
    char str2[40];
    char str3[40];

    memcpy(str2, str1, strlen(str1) + 1);
    memcpy(str3, "copy successful", 16);
    printf("str1: %s\nstr2: %s\nstr3: %s\n", str1, str2, str3);
}
~~~ 

### 결과
~~~
str1: Sample string
str2: Sample string
str3: copy successful
~~~

#### 참고
https://modoocode.com/77<br>
https://kldp.org/node/75686 --> unsigned char로 형 변환을 해야되는 이유