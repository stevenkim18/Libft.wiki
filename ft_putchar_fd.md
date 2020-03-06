## void ft_putchar_fd(char c, int fd);
파일 디스크립터에 문자 c를 출력하게 하는 함수

### write의 이해
~~~
write(fd, &c, 1);
~~~
write 함수의 첫번째 매개변수는 잘 모르고 1을 사용해 왔다 <br>
1은 표준 출력, 즉 콘솔 창을 말함. <br>
fd을 사용해서 파일이 열리면(fd은 3 이상) 그 파일 안에 문자 c를 출력. 

#### 참고
http://noplanlife.com/?p=1211