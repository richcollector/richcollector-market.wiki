## 🎃 없는 공간을 채우자
- Dummy 공간을 넣자
>로딩이 되기전에 이미지가 세팅이 되지 않거나, 정보가 없으면 UI가 이리저리 뚝뚝 떨어지고 옮겨지는 현상이 발생한다. 이때 사용자는 좋지 못한 경험을 하게되며, 이것을 잘 처리해야 사용자에게 좋은 경험을 줄 수 있기에 데이터가 없을 시에는 Dummy데이터가 들어가게끔 만들어 주었습니다.
- BestItem의 4개의 더미 데이터 생성
```jsx
new Array(4).fill('').map(el => (
    <Fragment key={uuidv4()}>
        <S.Item style={{ backgroundColor: 'red' }} />
    </Fragment>
))
```
- SellItem의 5개의 더미 데이터 생성
```jsx
new Array(5).fill('').map(el => (
    <Fragment key={uuidv4()}>
        <S.ItemBox style={{ backgroundColor: 'red' }} />
    </Fragment>
))
```
- 확인 영상

|            적용 전    |       적용 후      |
| :-------------------------: | :-----------------------------------------------: |
| <img width="600" alt="before" src="https://github.com/richcollector/richcollector-market/assets/104312779/30178eaa-8ceb-4087-8a99-fba955a1d54b" /> | <img width="600" alt="after" src="https://github.com/richcollector/richcollector-market/assets/104312779/48a3b142-cd37-4be7-a8fa-fb3330debcbb" />|
