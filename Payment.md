## ✌️ 안전한 결제
- impUid를 넘겨주어 2중 점검을 하여 포인트가 등록되도록 설정하였습니다.
```jsx
	const onClickPayment = () => {
		const IMP = window.IMP;
		IMP.init(`${process.env.NEXT_PUBLIC_IMP}`);

		IMP.request_pay(
			{
				pg: 'kakaopay',
				pay_method: 'card',
				name: '충전',
				amount: money,
				buyer_email: info[0].email,
				buyer_name: info[0].name,
				m_redirect_url: 'http://localhost:3000/mypage',
			},
			function (rsp: any) {
				createPointLoading({ variables: { impUid: rsp.imp_uid } })
					.then(res => {
						setIsModalOpen(false);
					})
					.catch(error => {
						console.error('error::', error);
					});
			},
		);
	};
```