#(node express + angular 2)

http://4dev.tech/2016/02/creating-a-live-auction-app-with-angular-2-node-js-and-socket-io/

여길 참고하고 내 입맛에 맞게 변형했다

일단 우려했던 것은

angular 2 자체에서도 라우팅 기능이 있는데, 

우리가 내부적으로 사용할 /query 엔드포인트와 충돌이 나지 않을까? 라는 점

일단 틀을 만들고 테스트한 결과 'express'에서는 문제가 없을 듯 하다

## 주요 설정 포인트는 다음과 같다.
- package.json 일단 express에 의해 생성된 것 위에, 기존 튜토리얼 때 썼던 내용 복사
- tsconfig.json 이것두 기존 튜토리얼 때 썼던 내용 복사함..

- app.js 잡다한 코드 제거
- app.js 에 /node_modules => __dirname + /node_modules/ 연결 (/node_modules/모듈명으로 접속 가능하게)

- 모든 건 public 디렉터리 안에 넣음 (**public 디렉터리를 기준으로 루트(/)로 생각하고 접근 가능**)
- **public/app** ; 기존의 app 밑에 있던 컴포넌트 들은 public 디렉터리 밑에 app이라는 디렉터리를 만들어 그 안에 넣음
  (그렇게 하는 게 해롭지 않아... 앵귤러 내부적으로 app을 기준으로 컴포넌트를 참고하는 듯...?)
- routes/index.js 에서 **루트('/') 접속시 /public/index.html를 서빙**하는 코드 작성 
- systemjs.config.js 파일 (튜토리얼 때 썼던 것) public 밑에 추가
- **app/**app.module.ts, **app/**app.component.ts, **app/**main.ts 생성! (튜토리얼꺼 거의 그대로)

### 잠깐 핵심 디렉터리를 정리하자면
- 기존의 app은 public/app
- html파일은 모두 public/index.html, public/templates에 위치
- stylesheets는 public/stylesheets
- 그 외의 라이브러리는 node_modules에 위치

참고로 **public에 위치한 애들은 public을 기준으로 /라고 생각**하면 된다.