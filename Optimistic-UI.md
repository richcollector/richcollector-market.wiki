## 🔥 좋아요
- 빠른 적용
>좋아요 같은 간단하면서도 빠른 피드백을 받아야하는 경우에 쓸 만한 최적화로 중요하지 않고 99%확률로 변하는 값일 때 사용하면 좋습니다. 이 수치를 바꾸면서 DB에 저장하고 그 값을 받아와 반영하는 것보다 미리 변경한 값을 사용자에게 보여주고, 나중에 값을 다시 받아와 확인하는 형식으로 작업하여 빠른 피드백을 할 수 있게 하였습니다.
- 적용 전 코드
>빠르게 작성하려는 욕심에 refetch()로 업데이트 때마다, 모든 값을 받아 왔었습니다.
```jsx
const onClickPick = async () => {
	try {
		await usedItemPick({
			variables: { useditemId: String(router.query.board_id) },
		});
		refetch();
	} catch (error) {
		if (error instanceof Error) Modal.error({ content: error.message });
	}
};
```
- 적용 후 코드
>update로 cache에 직접적으로 변화를 주어 빠른 피드백을 받을수 있도록 수정하였습니다.
```jsx
const onClickPick = async () => {
	try {
		await usedItemPick({
			variables: { useditemId: String(router.query.board_id) },
			update: (cache, { data }) => {
				cache.writeQuery({
					query: FETCH_USED_ITEM,
					variables: { boardId: String(router.query.board_id) },
					data: {
						fetchUseditem: {
							_id: String(router.query.board_id),
							__typename: 'Useditem',
							pickedCount: data?.toggleUseditemPick,
						},
					},
				});
			},
		});
	} catch (error) {
		if (error instanceof Error) Modal.error({ content: error.message });
	}
};
```

- 확인 영상

|            적용 전    |       적용 후      |
| :-------------------------: | :-----------------------------------------------: |
| <img width="600" alt="before" src="https://github.com/richcollector/richcollector-market/assets/104312779/d3bbd0df-fd70-4c8c-8147-14e6956a74e6" /> | <img width="600" alt="after" src="https://github.com/richcollector/richcollector-market/assets/104312779/12c58e06-9622-4070-93a9-4ec487f5bea4" />|