테트리스 만들기!!!
2013043166 김종우

프로젝트 소개
: 기본적인 테트리스 게임을 만들었습니다.

original code link
https://inventwithpython.com/tetromino.py

게임 실행
: 테트리스 게임에서 사용되는 테트리스 블럭의 종류는 아래의 사진에서 보이듯이 총 7개의 종류입니다.

![](https://github.com/kimjw13/qwer/blob/master/final%20project/screenshot/s5.jpg)

![](https://github.com/kimjw13/qwer/blob/master/final%20project/screenshot/s4.png)

위의 화면과 같이 처음에 코드파일을 실행하면 창이 띄워지고 여기서 키보드 아무키나 누르면 테트리스게임이 바로 실행됩니다.

![](https://github.com/kimjw13/qwer/blob/master/final%20project/screenshot/s1.png)

위의 화면은 게임이 실행되고 있는 모습입니다.
게임 배경화면은 카카오톡 이모티콘 캐릭터중 하나인 무지 캐릭터로 나타냈고
좌측 상단에는 기본적인 키보드키 설명을 나타내었고
우측 상단에는 원래 기본적인 level과 score, 다음블럭의 모양을 나타내는데 이를 나타내는 글자색이 배경화면과 잘 식별될수있도록
이 글자색들만 파란색으로 바꿔주었습니다
그리고 기본적으로 게임을 실행할때 노래가 나오게 했는데 배경음악은 평소에 스타크래프트를 좋아하기 떄문에 스타크래프트 테란 bgm을
사용하여서 한층 더 게임의 긴장감을 높일 수 있도록 하였습니다.
게임을 하면서 잠시 일시정지를 하고 싶을때에는 좌측상단에 설명과 같이 pause를 하면 되는데 이떄 사용되는 키보드는 'p'이며
아래의 사진과 같은 화면이 나오도록 하였습니다.
![](https://github.com/kimjw13/qwer/blob/master/final%20project/screenshot/s3.png)

일시정지를 해제하고 싶을때는 위의 화면에서 나오는 설명처럼 키보드 아무키나 눌러주면 다시 실행이 됩니다.

게임을 진행하면서 블럭을 다 없애지못하고 윗쪽까지 블럭이 모두 다 채워졌을때는 게임오버가 되는데 이때 나오는 화면은
아래와 같은 사진으로 꾸몄습니다.
![](https://github.com/kimjw13/qwer/blob/master/final%20project/screenshot/s2.png)

이떄 game over가 됐을때도 키보드 아무거나 눌러주면 다시 새로운게임을 진행할 수 있도록 하였습니다.

기본적인 알고리즘 
: 처음 게임을 실행시키면 main함수가 실행되고 여기서 키보드를 아무거나 클릭하면
rungame함수가 실행됩니다. 게임이 실행되면서 사용되는 테트리스 블럭, 게임실행창, 좌우측상단에 표시되는 정보 배경화면등은
따로 함수를 만들어 rungame 안에서 인용해서 사용합니다. pause와 같은 기능은 if문에서 keyboard_p가 입력되었을때
pause와 관련된 함수가 사용되도록 하였습니다.

--tetris block design
![](https://github.com/kimjw13/qwer/blob/master/final%20project/screenshot/o1.png)
![](https://github.com/kimjw13/qwer/blob/master/final%20project/screenshot/o2.png)
![](https://github.com/kimjw13/qwer/blob/master/final%20project/screenshot/o3.png)
![](https://github.com/kimjw13/qwer/blob/master/final%20project/screenshot/o5.png)

--tetris 게임 실행화면에서의 구조
![](https://github.com/kimjw13/qwer/blob/master/final%20project/screenshot/o4.png)

--tetris 처음화면창
![](https://github.com/kimjw13/qwer/blob/master/final%20project/screenshot/o6.png)


--teris 게임화면 기본 골격
![](https://github.com/kimjw13/qwer/blob/master/final%20project/screenshot/o7.png)
![](https://github.com/kimjw13/qwer/blob/master/final%20project/screenshot/o8.png)
![](https://github.com/kimjw13/qwer/blob/master/final%20project/screenshot/o9.png)


--tetris 게임 구조도

![](https://github.com/kimjw13/qwer/blob/master/final%20project/screenshot/o10.png)














