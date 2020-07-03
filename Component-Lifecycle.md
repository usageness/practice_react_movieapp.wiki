## Component Lifecycle

- **컴포넌트의 실행 순서 (생명 주기)**
- Render: componentWillMount() -> render() -> componentDidMount()
- Update: componentWillReceiveProps() -> shouldComponentUpdate() -> componentWillMount() -> render() -> componentDidUpdate()
- 이 외에도 컴포넌트는 많은 함수를 갖고있음.

