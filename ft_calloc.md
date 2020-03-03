## void *ft_calloc(size_t count, size_t size)
malloc 메모리를 할당 함. 다른 점은 할당 된 메모리에 0을 넣음. <br>

### 예시
~~~c
malloc(sizeof(char) * 10);
~~~
~~~c
calloc(10, sizeof(char));
~~~
같은 의미 