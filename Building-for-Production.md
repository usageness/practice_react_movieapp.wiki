## Building for Production

- **github hosting** 을 위해 아래 명령어를 사용한다.

`yarn build` 또는 `npm run build`

- `package.json` 파일에 아래 속성을 추가

```
"scripts": {
+   "predeploy": "npm run build",
+   "deploy": "gh-pages -d build",
     ...
}
"homepage" : "사용자 깃허브 레파지토리 url"
```

- npm 명령어를 통해 프로젝트에 gh-pages 추가

`npm install --save gh-pages`

- 배포 실행

`npm run deploy`

여기에서 나는 github repository를 찾을 수 없다는 오류가 났었는데,
경로상에는 아무런 문제가 없었고 아마 인증 문제가 아닐까 추측.
따라서 배포 명령어인 `gh-pages -d build` 를 입력해주면 성공적으로 퍼블리싱 된다.

삽질의 흔적은 [블로그 포스트](https://usage.tistory.com/43)에 정리해놓았음.

더 자세한 내용은 [공식문서](https://create-react-app.dev/docs/deployment/)를 참조!