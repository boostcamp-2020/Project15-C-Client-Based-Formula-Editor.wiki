## ✔️ 목표

→ 나만의 모듈을 NPM 사이트에 직접 배포해보기

→ [배포 결과](https://www.npmjs.com/package/react-typescript-chromium-extension-boilerplate) 

## 📖 NPM이란?

> [https://www.npmjs.com/](https://www.npmjs.com/)

→ 오픈소스 node.js 프로젝트, 모듈, 기타 자원등의 온라인 레포지터리

→ `npm install` 명령어를 통해 해당 라이브러리를 쉽게 설치 후 사용 가능

## 🎶 NPM 모듈 배포

### 1. Package.json 설정

→ `Name` : NPM 사이트에 배포될 모듈의 이름 (다른 모듈과 중복 x)

→ `Version` : [NPM 모듈 버젼](https://docs.npmjs.com/cli/v6/using-npm/semver) (수정사항이 있을 경우, 이전 버젼과 달라야함)

→ `Description` : NPM 사이트에 올라갈 모듈 설명

→ `Keyword` : 모듈의 키워드를 배열로 지정

→ `Homepage` : 프로젝트 홈페이지 URL

→ `Main` : 프로그램의 기본 진입 점을 지정

→ `Repository` : 코드가 실제 존재하는 주소

```
{
  "name": "react-typescript-chromium-extension-boilerplate",
  "version": "1.0.3",
  "description": "react-typescript-chromium-extension-boilerplate(no CRA)",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "webpack-dev-server --mode development",
    "build": "webpack --mode=production --progress"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/dooking/react-typescript-chromium-extension-boilerplate.git"
  },
  "keywords": [
    "react",
    "typescript",
    "chrome",
    "extension",
    "boilerplate"
  ],
  "author": "dooking (http://github.com/dooking)",
  "license": "ISC",
  "bugs": {
    "url": "https://github.com/dooking/react-typescript-chromium-extension-boilerplate/issues"
  },
  "homepage": "https://github.com/dooking/react-typescript-chromium-extension-boilerplate#readme",
  "dependencies": {
  },
  "devDependencies": {
  }
}
```

### 2. NPM 배포 과정

#### 1) NPM 사이트에서 회원가입을 한다 (이메일 인증 필수)

#### 2) npm adduser 혹은 npm login 명령어 입력

#### 3) npm publish  

> 참고자료
- [https://heropy.blog/2019/01/31/node-js-npm-module-publish/](https://heropy.blog/2019/01/31/node-js-npm-module-publish/)
- [리액트 타입스크립트 = 크롬 확장프로그램 만들기!](https://github.com/boostcamp-2020/Project15-C-Client-Based-Formula-Editor/wiki/%EB%A6%AC%EC%95%A1%ED%8A%B8---%ED%83%80%EC%9E%85%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-=-%ED%81%AC%EB%A1%AC-%ED%99%95%EC%9E%A5%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8-%EB%A7%8C%EB%93%A4%EA%B8%B0!)