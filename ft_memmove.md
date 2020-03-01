## void *memmove(void *dest, const void *src, size_t len);
memcpy와 거의 비슷하지만 dest와 src과 인접 메모리일 경우 memmove가 더 안전하다

### 예시
~~~c
#include <stdio.h>
#include <string.h>

int main(void)
{
        char array[10];

        memset(array, 0, sizeof(array));
        strcpy(array, "test");

        printf("original : %s\n", array);

        ft_memmove(array+2, array, strlen("test"));

        printf("after memmove : %s\n", array);
}
~~~
### 결과
~~~
original : test
after memmove : tetest
~~~

#### 참고
https://modoocode.com/78 <br>
http://ehpub.co.kr/memmove-%ED%95%A8%EC%88%98 <br>
https://m.blog.naver.com/PostView.nhn?blogId=sharonichoya&logNo=220510332768&proxyReferer=https%3A%2F%2Fwww.google.com%2F <br>
https://hand-over.tistory.com/47