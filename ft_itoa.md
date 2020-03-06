## char *ft_itoa(int n)
int형 정수 n 을 문자열 형태로 리턴

### 예시
~~~
n = 123 --> "123"
~~~

### 예제
~~~c
int main(void)
{
	printf("%s\n", ft_itoa(100000));
	printf("%s\n", ft_itoa(0));
	printf("%s\n", ft_itoa(1));
	printf("%s\n", ft_itoa(-3810853));
	printf("%s\n", ft_itoa(2147483647));
	printf("%s\n", ft_itoa(-2147483648));
	printf("%s\n", ft_itoa(-1000001));
}
~~~
### 결과
~~~
100000
0
1
-3810853
2147483647
-2147483648
-1000001
~~~