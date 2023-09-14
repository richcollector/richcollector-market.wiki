## 🎎 Access Token
- Recoil
>API 전송 시 항상 필요한 값이라, 전역으로 쓸 수 있게 Recoil로 변수를 세팅하였습니다.
```jsx
export const accessTokenState = atom({
  key: "accessTokenState",
  default: "",
});
```

- 로그인
>로그인 시 세팅 된 Rocoil 변수에 accessToken을 넣어주었습니다.
```jsx
setAccessToken(result.data?.loginUser.accessToken ?? '');
```

- AplloProvider
>공통으로 들어가는 부분이라 항시 headers에 들어갈 수 있도록 세팅을 하였습니다.
```jsx
  const uploadLink = createUploadLink({
    uri: `${process.env.NEXT_PUBLIC_BASE_API}`,
    headers: {
      Authorization: `Bearer ${accessToken}`,
    },
    credentials: "include",
  });
```

## 🔥 Refresh Token
- Recoil
>accessToken의 만료시간이 지나면 쿠키에 저장된 refreshToken으로 다시 accessToken을 가져와야 하는데 전역에서 사용할 수 있게 selector로 함수를 세팅하였습니다.
```jsx
export const restoreAccessTokenLoadable = selector({
  key: "restoreAccessTokenLoadable",
  get: async () => {
    const newAccessToken = await getAccessToken();
    return newAccessToken;
  },
});
```

- useAuth
>로그인이 되어야지만, 확인할 수 있는 페이지는 토큰을 체크한 후 없으면 로그인 페이지로 리다이렉트 되게 하였습니다.
```jsx
export function useAuthCheck() {
	const router = useRouter();
	const auth = useRecoilValueLoadable(restoreAccessTokenLoadable);
	const [accesssToken, setAccessToken] = useRecoilState(accessTokenState);

	useEffect(() => {
		const checkAuth = async () => {
			try {
				const accessToken = await auth.toPromise();
				if (!accessToken) {
					Modal.warning({
						title: 'This is a warning message',
						content: '로그인을 하셔야 이용하실 수 있습니다.',
					});
					router.push('/login');
				} else if (accessToken) {
					setAccessToken(accessToken);
				}
			} catch (error) {
				console.error('Error checking auth:', error);
			}
		};

		if (!accesssToken) checkAuth();
	}, []);
}
```
- Apollo
>API호출 시 accssToken이 만료되어 없으면 자동으로 refreshToken을 이용하여 값을 가져올 수 있도록 세팅하였습니다.
```jsx
  const errorLink = onError(({ graphQLErrors, operation, forward }) => {
    if (typeof graphQLErrors !== "undefined") {
      for (const err of graphQLErrors) {
        if (err.extensions.code === "UNAUTHENTICATED") {
          return fromPromise(
            getAccessToken().then((newAccessToken) => {
              setAccessToken(newAccessToken ?? "");
              operation.setContext({
                headers: {
                  ...operation.getContext().headers,
                  Authorization: `Bearer ${newAccessToken}`,
                },
              });
            }),
          ).flatMap(() => forward(operation));
        }
      }
    }
  });
```
