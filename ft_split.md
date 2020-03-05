## char **ft_split(char const *s, char c)
문자열 s를 문자 c로 쪼갠 문자열 배열을 리턴

### 예제
~~~c
#include <stdio.h>

int main(void)
{
	 char	**words;

	 words = ft_split("  He   llo   !  123 ", ' ');
	 while (*words)
	 {
		printf("%s\n", *words);
		words++;
	 }

}
~~~

### 결과
~~~
He
llo
!
123
~~~