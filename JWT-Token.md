## 🎎 Access Token
- 로그인
```jsx
setAccessToken(result.data?.loginUser.accessToken ?? '');
```

- Recoil
```jsx
export const accessTokenState = atom({
  key: "accessTokenState",
  default: "",
});
```

- AplloProvider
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

- 