## void ft_lstiter(t_list *lst, void (*f)(void *));
연결 리스트의 모든 content들을 변경 시키는 함수(모든 리스트에 함수 f를 적용시켜 content를 변경하는 함수)

### 매개변수
lst --> 시작 리스트, f --> 매개변수로 기존의 content를 받아서 변경하는 함수