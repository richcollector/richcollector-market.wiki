## ✨ 다시 사용하는 것은 기억하자
- 재사용 데이터, 함수, 컴포넌트
>한 번 사용되었거나, 계산을 한 함수를 기억하였다가 재사용하도록 만들어주어 성능을 최적화 하는 방식입니다. 상위 컴포넌트는 바뀌었지만, 하위 컴포넌트가 바뀌지 않는 경우 하위 컴포넌트는 무분별한 렌더링을 겪게 되는데 이를 방지할 수 있어 사용해주었습니다.
```jsx
export default memo(ReCommentList);
```
- 확인 영상

|            적용 전    |       적용 후      |
| :-------------------------: | :-----------------------------------------------: |
| <img width="600" alt="before" src="https://github.com/richcollector/richcollector-market/assets/104312779/326c0b5f-462f-4a88-baa8-4e8beeb03b57" /> | <img width="600" alt="after" src="https://github.com/richcollector/richcollector-market/assets/104312779/209adf37-5739-432e-8894-056fa41943a3" />|