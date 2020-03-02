## size_t strlcat(char *dest, const char *src, size_t dstsize)

### 리턴
dstsize가 dest의 길이 보다 작으면 --> src의 길이 + dstsize <br>
그 외에는 dest의 길이와 src의 길이의 합을 리턴

### 예제
~~~c
#include <stdio.h>
#include <string.h>

int main(void)
{
	int i;
	for(i = 0; i < 14; i++)
	{
		char dest[50] = "Hello";
		char src[50] = "World!!";
		printf("ori %lu %s\n", strlcat(dest, src, i), dest);
		char dest2[50] = "Hello";
		char src2[50] = "World!!";
		printf("cus %zu %s\n", ft_strlcat(dest2, src2, i), dest2);
	}
}
~~~

### 결과
~~~
ori 7 Hello
cus 7 Hello
ori 8 Hello
cus 8 Hello
ori 9 Hello
cus 9 Hello
ori 10 Hello
cus 10 Hello
ori 11 Hello
cus 11 Hello
ori 12 Hello
cus 12 Hello
ori 12 Hello
cus 12 Hello
ori 12 HelloW
cus 12 HelloW
ori 12 HelloWo
cus 12 HelloWo
ori 12 HelloWor
cus 12 HelloWor
ori 12 HelloWorl
cus 12 HelloWorl
ori 12 HelloWorld
cus 12 HelloWorld
ori 12 HelloWorld!
cus 12 HelloWorld!
ori 12 HelloWorld!!
cus 12 HelloWorld!!
~~~

#### 참고
https://gawoori.net/strlcat-3-%EB%A6%AC%EB%88%85%EC%8A%A4-%EB%A7%A4%EB%89%B4%EC%96%BC-%ED%8E%98%EC%9D%B4%EC%A7%80/ <br>
https://m.blog.naver.com/PostView.nhn?blogId=01191879872&logNo=221111654384&proxyReferer=https%3A%2F%2Fwww.google.com%2F