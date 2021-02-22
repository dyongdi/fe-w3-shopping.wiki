## 2021.02.22. 월요일

- 미루고 미루던 express를 설치해보았다. 아직은 app.js로 Hello, Express만 띄워둔 상태.. 
- scss 사용을 위해 개발환경 세팅 중이다.
- 브라우저는 sass/scss 문법을 알지 못하기 때문에 css로 컴파일하는 작업이 필요하다. 다양한 컴파일러가 있고 vsc에 extension도 있다.
- Sass는 2006년 Ruby로 처음 개발되었고 이후 Ruby Sass를 C++로 포팅한 `Libsass`, node.js 환경에서 Libsass를 사용할 수 있는 `node-sass` 등 다양한 포팅 버전이 등장했다. Sass는 최근에 `Dart Sass`로 재구현되었다. **Libsass나 node-sass는 현재 유지 관리는 되고 있으나 폐지되었**으므로 Dart Sass를 사용하도록 하자. (출처 - [poiemaweb](https://poiemaweb.com/sass-basics))


---

# sass / scss 개발환경 구축하기

[sass 공식 사이트](https://sass-lang.com/install)

<br>

`npm install -g sass` 입력 시 나오는 에러
![](https://images.velog.io/images/dyongdi/post/b1494a0a-0aed-4214-8369-b8f28cbfd050/image.png)

검색해봤더니, `sudo npm install --unsafe-perm -g node-sass` 하면 된다길래 했더니 `node-sass`로 설치가 되었다.

![](https://images.velog.io/images/dyongdi/post/fb1796f7-8d72-4142-b8fa-d0ae74d80056/image.png)

<br>

흠.. 근데 node-sass는 폐지됐으니까 사용하지 말라는 말이 마음에 걸려서, homebrew를 이용해 dart sass를 설치해보았다. 명령어는 `brew install sass/sass/sass`

![](https://images.velog.io/images/dyongdi/post/c448e632-a87a-4e99-a6a3-e8ff2e479c2b/image.png)

버전을 확인해보니 정상적으로 설치가 된 듯하다.

---

[Node-Sass or Dart-Sass : The CSS Preprocessor Dilemma](https://itnext.io/the-css-preprocessor-dilemma-node-sass-or-dart-sass-32a0a096572)

**Node-Sass**, **Dart-Sass** (JS compiled version), **Dart-Sass** (Dart version runs in Dart VM) 세 버전의 컴파일 속도를 비교한 글이다. 봐도 뭔 소린지 다 이해된 건 아니지만 댓글에 RIP node-sass 이런 말도 있곸ㅋㅋㅋㅋ 일단 deprecated라는 게 제일 마음에 걸려서 node-sass는 왠지 쓰기가 싫었다. 😕 링크된 글의 결론은 다음과 같다.

![](https://images.velog.io/images/dyongdi/post/4e380de5-98c9-4e85-9677-74586dc0c76d/image.png)

1. For smaller or typical Sass projects, Dart-Sass(JS) is perfect, it’s easy to install without any external binding dependencies like node-sass.
**작은 sass 프로젝트에서는 Dart-Sass(JS)가 펄풱. 외부의 다른 dependencies 없이, 걍 설치하기 쉬움!**

2. If your sass files take time to compile and if Node-Sass supports all the features you used, then go with Node-Sass!
**님의 sass 파일들이 컴파일 하는 데에 시간이 좀 걸리고, 사용한 기능들이 Node-Sass를 지원한다? 그럼 Node-Sass 쓰셈!**

3. If installing Dart-Sass(Dart VM) on your machine is not a problem, Dart-Sass is the best option.
**님의 기기에 Dart-Sass(Dart VM)를 설치하는 게 문제가 없다? 그럼 Dart-Sass가 베스트!**

4. Also consider Node-Sass is deprecated and they won’t add new features.
**Node-Sass는 폐지됐고 새로운 기능을 업데이트 안해준다는 것을 기억하셈~!**

<br>

# 트랜스파일 설정하기

[poiemaweb](https://poiemaweb.com/sass-basics)에 잘 나와있어서 보고 따라했다. scss 파일을 수정하면 그 파일을 트랜스파일링 한 css 파일도 같이 수정되도록 설정해놓았다. `package.json`이 참 신기하구만! 그리고 `npm run build:sass` 명령어를 쓰니까 css 파일로 딱 바뀌는데 (신기..🥺) extension이 꼭 필요하나? 이 생각이 들었다. 사실 다른 컴파일러나 익스텐션 아직 안 깔아보긴 했다. ㅎ ㅎ