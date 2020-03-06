## void *ft_calloc(size_t count, size_t size)
malloc 처럼 메모리를 할당 함. 다른 점은 할당 된 메모리에 0을 넣음. <br>

### 예시
~~~c
malloc(sizeof(char) * 10);
~~~
~~~c
calloc(10, sizeof(char));
~~~
같은 의미 

#### 참고
https://pangtrue.tistory.com/4 <br>
https://newind2000.tistory.com/137 <br>
https://m.blog.naver.com/PostView.nhn?blogId=timesea821&logNo=220971085446&proxyReferer=https%3A%2F%2Fwww.google.com%2F <br>
https://m.blog.naver.com/PostView.nhn?blogId=sharonichoya&logNo=220501158281&proxyReferer=https%3A%2F%2Fwww.google.com%2F