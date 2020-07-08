## Promises

- javascript의 새로운 컨셉 : **비동기**
- 모든 작업 수행은 다른 작업 수행의 완료와 관계 없이 이루어짐.
- `fetch`, `promise` 를 이용하면 시나리오를 관리하기 수월해짐.

```
componentDidMount() {
        fetch('https://yts.mx/api/v2/list_movies.json?sort_by=like_count')
            .then(response => response.json())
            .then(json => console.log(json))
            .catch(err => console.log(err))
    }
```

- `then` 함수는 1개의 attribute만 부여함. (fetch의 결과물인 object)
- response의 이름은 굳이 response일 필요없다.
- `fetch()`는 `XMLHttpRequest()` 의 진화형? 훨씬 간편해지긴 했다.
- 근데 `XMLHttpRequest()` 이거 **php** 할때 본 것 같은 기분...