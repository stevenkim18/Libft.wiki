## void ft_lstadd_front(t_list **lst, t_list *new);
시작 리스트를 추가하는 함수

### 코드 설명
~~~c
void	ft_lstadd_front(t_list **lst, t_list *new)
{
	t_list *temp;

	temp = *lst;
	*lst = new;
	new->next = temp;
}
~~~
기존에 있는 연결 리스트의 시작을 가르키는 lst와 새로 추가할 리스트 new;
1. 기존에 있던 리스트를 임시 공간에 저장
2. 새로운 리스트 new를 시작 리스트 주소에 저장
3. 세로운 리스트의 노드(next) 가 임시 공간에 저장된 리스트를 가르키게 함.

#### 참고
https://dojang.io/mod/page/view.php?id=645 <br>
https://42born2code.slack.com/archives/CU6MTFBNH/p1583048476051100 <br>
https://42born2code.slack.com/archives/CU6MTFBNH/p1582966437405700
