## Loading states

- 데이터가 없을때 필요한 **Loading state**.
- 예제 말고도 이후 외부에서 데이터를 받아올때 시간이 걸린다던가 하는 상황에서, 비동기적인 동작이 필요할때 유용해보인다.
- 삼항 연산자 `?` 를 사용하여 다음과 같이 작성한다.

```
{this.state.movies ? this._renderMovies() : 'Loading' }
```