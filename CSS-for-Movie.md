## CSS for Movie

- 많은 양의 텍스트를 짧게 보여주는 [multiline ellipsis component](https://www.npmjs.com/package/react-lines-ellipsis)
- 삼항 연산자`?`를 사용하면 클래스 이름도 정해줄 수 있음

`<div className={movies ? "App" : "App--loading"}>`


- 컴포넌트 `Movie__Column`의 이름이 Movie__Column**S** 여서 한동안 스타일 적용이 안됐었다. 이거 찾느라 진땀뺀...

## 가상 클래스, 가상 요소

`:last-child`
- 부모 요소 안에 있는 마지막 자식만 선택하는 선택자

`!important`
- 기존의 순서를 무시하고 우선적으로 적용시킴 (많이 사용하지 않는 것을 권장)

