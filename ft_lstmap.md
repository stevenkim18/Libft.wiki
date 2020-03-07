## t_list *ft_lstmap(t_list *lst, void *(*f)(void *), void (*del)(void *));
연결 리스트에 있는 content들을 f 함수에 적용 시켜 저장한 연결 리스트를 새로운 메모리 할당하여 리턴하는 함수

### 매개변수
lst --> 시작 리스트<br>
f --> 기존의 content를 매개변수로 받아 새로운 content를 리턴하는 함수<br> 
del --> 필요에 따라 content를 삭제할 때 쓰는 함수(중간 메모리 할당에 실패 했을 떄 이전까지 새로 생성된 연결 리스트를 삭제 할때 쓰임)

#### 참고
https://42born2code.slack.com/archives/CU6MTFBNH/p1583131835164500?thread_ts=1583131835.164500