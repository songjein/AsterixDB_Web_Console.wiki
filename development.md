#개발 방법
일단 시스템에서

**git config --global user.name '깃헙이름'**

**git config --global user.email '깃헙에 등록된 이메일'**
을 등록하셔야

Commit 하실 때, 이름이 올라갑니다

그 이후에 
**git clone https://github.com/songjein/AsterixDB_Web_Console.git**

받으신 다음 **npm install** 후
### 작업은 public 폴더 밑에 app에서 하시면 됩니다.
### 서버 실행은 **npm start**

작업 끝나신 후엔

1. **git status** 한번 쳐서 수정 사항 확인 후

2. **git add .** (.까지) 명령으로 커밋을 하기 위한 준비를 하고

3. **git commit -m "진행한 작업 내용"** 으로 커밋을 하신 후 
(참조 : https://github.com/songjein/AsterixDB_Web_Console/commits/master)

4. **git push origin master** 명령을 치신 후에, 깃헙 아이디, 비밀번호를 치시면 최종적으로 깃헙 저장소에 푸쉬가 됩니다

항상 작업 시작하시거나 푸쉬하기 전엔, **git pull origin master** 를 한번 쳐줘서 
저장소로부터 최신 코드로 업데이트 하시고 나서 푸쉬하시면 될꺼같습니다

## 항상 테스트가 끝나고 나서 푸쉬하는 게 좋을 것 같습니다