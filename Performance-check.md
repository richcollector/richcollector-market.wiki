## 🎎 page-speed-insight
- 도메인 주소로 웹페이지의 성능 점검
>중고마켓 프로젝트는 API문제로 배포를 할 수 없어서, 이 부분의 성능 점검을 하지 못하였지만, 다른 프로젝트에서 진행해볼 예정입니다.

## 🔥 React Develope Tools
- React 전용 Performance 확인
>이벤트 시 리렌더링 부분을 확인하여, 불필요하게 렌더링 되고 있는 부분을 개선할 수 있었습니다.
- 확인 영상

|             녹화    |       확인      |
| :-------------------------: | :-----------------------------------------------: |
| <img width="600" alt="before" src="https://github.com/richcollector/richcollector-market/assets/104312779/30178eaa-8ceb-4087-8a99-fba955a1d54b" /> | <img width="600" alt="after" src="https://github.com/richcollector/richcollector-market/assets/104312779/48a3b142-cd37-4be7-a8fa-fb3330debcbb" />|

## 🎉 Performance 
- 개발자 Performance Tap 활용
>어떤 코드가 시간을 많이 잡아먹는지, netWork 소통이 일어날 때 걸리는 시간 등 전반적인 기능들의 걸리는 시간을 알 수 있었습니다.
- 확인 영상

|            녹화    |       확인      |
| :-------------------------: | :-----------------------------------------------: |
| <img width="600" alt="before" src="https://github.com/richcollector/richcollector-market/assets/104312779/30178eaa-8ceb-4087-8a99-fba955a1d54b" /> | <img width="600" alt="after" src="https://github.com/richcollector/richcollector-market/assets/104312779/48a3b142-cd37-4be7-a8fa-fb3330debcbb" />|

## 🎎 console.time
- `console.time`과 `console.timeEnd`을 이용한 성능 체크
>`console.time("=== 개별 Promise 각각 ===");` `console.timeEnd("=== 개별 Promise 각각 ===");` 같은 내용으로 넣고 이사이에 체크할 코드를 넣어주면, 해당 로직의 처리에 소요 시간을 알 수가 있습니다.
- Image 업로드 성능체크 할 때 사용 👉 [Image 성능 체크 활용](https://github.com/richcollector/richcollector-market/wiki/Image)


