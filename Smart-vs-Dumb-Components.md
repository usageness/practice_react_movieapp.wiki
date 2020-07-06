## Smart vs Dumb Components

- `state` 없이 `props` 만 존재하는 경우 클래스 컴포넌트(class Component) 대신 함수형 컴포넌트(functional Component)를 사용가능.
- 코드가 적어지고 구조를 파악하기 쉬워진다.
- functional component의 경우 `this` 가 없으니 주의 (이미 props를 사용하므로)
- 다만 `state` 가 사라지므로 데이터에 따라 업데이트 되고, 시시각각 변하는 동작들은 할 수 없게된다.