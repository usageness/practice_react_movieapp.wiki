## Async Await

```
_getMovies = async () => {
        const movies = await this._callApi();
        this.setState({
            movies
        })
    }
```

- 이전 작업이 끝나는것과 무관하게 다음 작업이 시작됨. (promise)
- 많은 양의 callback에서 벗어날 수 있음. (then then then then...)


- 많은 function을 불러와야 하는데, 크기가 큰 하나의 함수보단 여러개의 작은 함수로 나누는것이 좋다.
- 컴포넌트의 key로 index를 사용하는 것은 권장하지 않음. 느림.