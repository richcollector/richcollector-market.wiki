## ✨ 사용 방식
- 레이아웃
```jsx
export default function Layout(props: ILayoutProps): JSX.Element {
	const router = useRouter();
	const isHidden = HIDDEN.includes(router.asPath);
	return (
		<>
			<LayoutHeader />
			{!isHidden && <LayoutNavigation />}
			{!isHidden && <LayoutBannerUI />}
			<Wrapper>
				<Component>{props.children}</Component>
				{!isHidden && (
					<BlankBox>
						<FlotiongItem />
					</BlankBox>
				)}
			</Wrapper>
			{!isHidden && <LayoutFooter />}
		</>
	);
}
```

## 🤔 Floating preview Product 사용이유
- 사용자의 편리성
>인터넷 쇼핑을 하다보면 방금 전에 봤던 상품을 다시 보고 싶을 때가 많아, 로그인과 회원가입을 제외한 페이지에서는 항상 볼 수 있게 구성하였습니다.

- 테블릿과 모바일
> 테블릿과 모바일로 볼 때는 많은 정보를 주기 보다는 빠른 접근이 중요할 것 같아 Floating preview Product 보이지 않게 설정하였습니다.