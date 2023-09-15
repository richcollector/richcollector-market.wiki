##  ✌️필요할 때 사용하자
- 당장은 필요없는 라이브러리
>페이지가 로딩될 때, 필요하지 않고 사용자와 `Interaction`을 할 때 사용되는 것들은 페이지 로딩 후 받는 식으로 처리를 하면 초기 로딩에 도움을 줄 수 있습니다.
- Modal 라이브러리가 사용 될 때 import
```jsx
if (!accessToken) {
	const { Modal } = await import('antd');
	Modal.warning({
		title: 'This is a warning message',
		content: '로그인을 하셔야 이용하실 수 있습니다.',
	});
	router.push('/login');
} else if (accessToken) {
	setAccessToken(accessToken);
}
``