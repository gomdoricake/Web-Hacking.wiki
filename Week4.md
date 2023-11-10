### vi 에디터에서 가끔 readonly 모드로 들어가질 때가 있는데, sudo 로 들어가야 vi 에디터로 파일 편집 가능함. 

## 드림핵 문제들에 대한 해답

1. image-storage

https://man-25-1.tistory.com/127

2. file-download-1

https://mokpo.tistory.com/29

3. web-ssrf

https://kshind.tistory.com/47


## 에러를 해결할 때 참고한 자료

* 아파치 서버 구동 에러 해결: https://velog.io/@jiyoung/Apache  
* php.ini 위치 찾기: https://4wxyz.tistory.com/entry/리눅스-php-phpini-파일-위치-찾기
* mysql 설치하기: https://velog.io/@seungsang00/Ubuntu-우분투에-MySQL-설치하기


## 해결하지 못한 문제

1. test.php 파일을 만들고 http://localhost/test.php 에 접속했더니 화면에 아무것도 나타나지 않는다. 왜 그런 것일까?
몇 시간 삽질해도 뚜렷한 답은 못찾았다. 

php 코드가 executing 되는 게 아니고 화면에 php 코드 자체가 렌더링 된다. 왜 그런 걸까?

---> 아 드디어... 해결책 사이트:  
https://linuxconfig.org/linux-apache-not-executing-php-files-solution

php.ini 파일 수정
https://itcenter.yju.ac.kr/xe_board_tech_linux/6208


2.
```
id: admin
pw: admin1234
```
인데,
```
id: admin*
pw: 1234
```
라고 치면 에러 문구가 화면에 뜬다. 
그런데
```
id: admin'
pw: 1234
```
라고 치면 화면에 에러 문구도 뜨지 않고 흰 화면으로 남아있는다. 왜 그런 걸까?

```echo $db_conn```
를 해보아도 아무것도 뜨지 않는다. 