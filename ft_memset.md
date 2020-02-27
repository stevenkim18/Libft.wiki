## void *memset(void *b, int c, size_t len);
b포인터 위치에 값 c를 길이 len 만큼 채움

### 예시

~~~c
#include <stdio.h>
#include <string.h>

int main() 
{
    char str[] = "almost every programmer should know memset!";
    memset(str, '-', 6);
    puts(str);
}
~~~

### 결과
~~~
------ every programmer should know memset!
~~~

#### 참고
https://modoocode.com/104<br>
https://www.unix.com/man-page/mojave/3/memset/



