## 2021.02.23. 화요일

- 별 생각 없이 썼던 `npm start`는 `package.json`의 `scripts` 부분에 등록을 해줬기 때문에 동작하는 것이었다. 내가 쓴 건 start를 입력하면 nodemon이 app.js를 실행하게 하겠다! 이런 뜻
![](https://images.velog.io/images/dyongdi/post/8b179b8d-bc27-4860-a7bb-471463b8f0a0/image.png)

- 어제 sass를 깔면서 났던 에러에 대해서 young이 설명을 해주셨다. 설치하는 게 외부 모듈을 가져오는 일이기 때문에 악성 코드가 있을 위험이 있다. 그래서 평소에는 권한이 없어서, `npm install -g sass` 처럼 그냥 명령어를 쓰면 정상적으로 설치가 안 되는 경우가 많다고 한다. 그렇기 때문에 관리자 권한으로 실행(`sudo ~`)하면 설치가 되는 것이다.
homebrew는 맥에 기본적으로 내장되어 있는 package manager인데 어느 정도 신뢰성 있는? 안전한? 모듈들이 들어있기 때문에 따로 `sudo` 라고 하지 않아도 설치가 되었던 것이다.

- `--watch` 옵션을 사용해 scss 파일이 바뀌면 css 파일도 바뀌도록 했다. 이건 명령어가 실행되는 동안에만 작동하기 때문에 터미널에 켜놓고, 다른 작업은 새로운 다른 터미널에서 하면 된다. 근데 express 서버도 띄워놓아야 하니, 결론적으로는 <u>3개의 터미널을 사용해야하는</u> 다소 번거로운 문제가 생긴다. 이걸 해결한 사람이 있었으니... 그 이름은 바로 _**Beemo**_... [비모의 wiki 바로가기](https://github.com/jeonyeonkyu/fe-w3-shopping/wiki/%EC%82%AC%EC%A0%84%EB%B0%B0%ED%8F%AC-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0-(express,sass,webpack))
package.json의 설정을 조금 바꿔주면 해결된다~! 나는 일단 터미널 3개로 써보다가 정 불편하면 비모처럼 해봐야겠다. 사실 아침에 팀원들이랑 같이 좀 해봤는데 뭔가 잘 안됐어서.. ㅎㅎ

- 폴더 구조를 변경했다. <전> 상태에서 `app.js`에 `app.use(express.static(path.join(__dirname, 'public')));` 이렇게 static 설정(?)을 하는데 자꾸 css가 안먹혀서.. [express 사이트](https://expressjs.com/ko/starter/static-files.html)에 나와있는 방법 다 시도해보고 절대경로, 상대경로 이것저것 해봤는데 잘 안 돼서 동료들에게 도움을 요청했다. 원인이 폴더 구조 때문인지는 모르겠는데, 폴더 구조를 바꾸고 그에 맞게 app.js와 package.json을 약간씩 수정해주니까 동작이 됐다. 
![](https://images.velog.io/images/dyongdi/post/b9761189-4103-40a1-9642-ab480270b796/image.png)

- 추가로, 나는 `app.js`도 js 파일이니까 js폴더에 같이 넣어야지~ 라고 생각하면서 어제 왼쪽처럼 폴더 구조를 짠 거였는데, 프론트 단의 코드와 서버 코드를 분리해줘야 한다.(고 홍선생이 말했다.) `app.use(static어쩌고)`를 하면 지정해둔 경로(폴더)의 파일들이 클라이언트로 서빙되어 개발자도구의 source 탭에서 확인이 가능하다. 서버 코드와 프론트 코드가 섞여있으면 안 되는 이유이기도 하다. 서버 코드는 노출되면 안 되니까!

- 오늘 시작 전에 세 가지 의문이 있었는데, html과 css 틀을 좀 잡아두고 하려다가 static 에서 삽질을 너무 오래 해서 html, scss, 데이터 전부 다 진척이 없당.
	
    - 어떤 데이터들을 서버에서 받아와야 하는가
    - 서버에서 어떻게 받아오는가
    - 서버에는 어떻게 저장이 되어있는가