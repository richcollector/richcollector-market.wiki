## 🔥 검색
- 검색 시 자동으로 API 호출
>`Debounce`는 기존에는 `setTiemOut`으로 작업을 많이 하였지만, 관련 라이브러리가 있다고하여 사용해보았습니다. 간편하게 사용할 수 있고, 빠른 최적화가 필요할 때 요긴하게 쓸 것 같습니다. 검색어의 입력을 마친 뒤 0.5초 뒤에 API를 호출하여 검색값을 가져오게 하여, 무분별한 API사용을 막고 사용자의 편리성을 높였습니다.
>
```jsx
import _ from 'lodash';
const getDebounce = _.debounce(value => {
	void refetch({ search: value, page: 1 });
}, 500);

const onChangeSearch = (event: ChangeEvent<HTMLInputElement>): void => {
	getDebounce(event.currentTarget.value);
};
```

## ✨ 스크롤 이벤트
- 과한 이벤트의 발생
>스크롤을 올리고 내리며 발생하는 무수한 이벤트를 `?`를 이용하여 개선하고자 하였습니다. 
```jsx
asd
```
- 확인 영상

|            적용 전    |       적용 후      |
| :-------------------------: | :-----------------------------------------------: |
| <img width="600" alt="before" src="https://github.com/richcollector/richcollector-market/assets/104312779/30178eaa-8ceb-4087-8a99-fba955a1d54b" /> | <img width="600" alt="after" src="https://github.com/richcollector/richcollector-market/assets/104312779/48a3b142-cd37-4be7-a8fa-fb3330debcbb" />|