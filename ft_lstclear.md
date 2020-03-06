## void ft_lstclear(t_list **lst, void (*del)(void *));
모든 리스트들을 삭제 하는 함수

#### 주의사항
~~~
*lst->next ❌ (*lst)->next ⭕️  
~~~