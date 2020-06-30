## Component & JSX
- 가장 먼저 필요한 요소에 따라 컴포넌트를 지정한다.
- 모든 컴포넌트는 render function을 가지고 있다. (출력, return)
- 렌더링을 마친 소스들은 public -> index.html 로 보내준다

> App.js -> index.js -> index.html

### App.js
```
function App() {
  return (
    <div className="App">
    hello!
    </div>
  );
}

export default App;
```

### index.js
```
import App from './App'
...
ReactDOM.render(<App />, document.getElementById('root'));
```

### index.html
`<div id="root"></div>`



- JSX : 리액트 컴포넌트를 만들때 사용하는 언어