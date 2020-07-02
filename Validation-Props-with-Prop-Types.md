## Validating Props with Prop Types

- React에서 요소가 많을 경우, 고유한 key를 부여해야함
- 일단은 index 정도로 이해해도 될 것 같다.

## proptype deprecated issue

15.3 버젼부터 기존 React.proptypes 가 deprecate 되면서 별도의 라이브러리를 불러와야한다.

ㅤ

아래 명령어로 설치하고,

`npm install -save prop-types`

ㅤ

헤더에 아래 내용을 추가한다.

`import PropTypes from 'prop-types';`

ㅤ

```
static propTypes = {
    value: PropTypes.string
}
```

ㅤ

`.isRequired`


받으려고 하는 형 다음에 위 코드를 붙이면 반드시 필요한 요소로 놓을 수 있음.
