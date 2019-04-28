# 나만의 쉘 만들기

제가 만든 happpy_shell 은 happpy_shell.c 하나의 소스코드로 이루어져있습니다.
먼저 input을 get해올 argv를 선언, 크기를 할당해주고 while 안으로 들어가 argv의 reset을 합니다.

input의 empty 판단은 string length로 판단하며 input이 비었을시 반복문 끝자락 come_here로 goto 처리 합니다.

input이 exit일시 할당된 input을 초기화하고 shell process를 종료합니다.

argv에 받는 인자들의 크기는 최대 8개로 설정해 놓았으며 strtok으로 input을 각 인자로 분류합니다.

cd 커맨드가 확인된 경우 chdir함수를 이용, 작업중인 directory의 위치를 입력받은 인자가 가리키는 path로 변경합니다.

그 외의 커맨드는 fork 함수를 이용해 shell 소스의 while안을 계속 도는 parent와 입력받은 인자를 execvp함수로 실행시키고 종료될 child 로 나누게 됩니다.

이때 parent는 argv의 인자들중 "&"이 있는지 확인, "&"이 확인된다면 child를 wait하지 않고 바로 come_here의 위치로 이동하게 되며 그 이후 쉘이 exit 명령을 받을때까지 작업을 반복하게 됩니다.

자세한 shell의 작동 알고리즘은 다음 페이지에 diagram으로 표현 해 놓았습니다.