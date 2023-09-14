## GraphQl
- 설정만 잘하면 유용한 라이브러리
>캐싱을 위한 설정 / 처음 API을 제공해주기 위한 설정 / 파일 업로드를 위한 설정 / 설정 설정... 설정의 연속이었습니다. 그 만큼 설정을 해두면 여러모로 쓸모가 있었기에 초기에 들였던 시간이 아깝지 않을 만큼의 성능 최적화를 보여주었습니다.
```jsx
import {
  ApolloClient,
  ApolloLink,
  ApolloProvider,
  InMemoryCache,
  fromPromise,
} from "@apollo/client";
import { useRecoilState, useRecoilValueLoadable } from "recoil";
import {
  accessTokenState,
  restoreAccessTokenLoadable,
} from "../../../commons/store";
import { onError } from "@apollo/client/link/error";
import { getAccessToken } from "../../../commons/libraries/getAccessToken";
import { useEffect } from "react";
import { createUploadLink } from "apollo-upload-client";

interface IAplloSettingProps {
  children: JSX.Element;
}

const GLOBAL_STATE = new InMemoryCache();

export default function ApolloSetting(props: IAplloSettingProps): JSX.Element {
  const [accessToken, setAccessToken] = useRecoilState(accessTokenState);
  const token = useRecoilValueLoadable(restoreAccessTokenLoadable);

  useEffect(() => {
    void token.toPromise().then((newAccessToken) => {
      setAccessToken(newAccessToken ?? "");
    });
  }, []);

  const uploadLink = createUploadLink({
    uri: `${process.env.NEXT_PUBLIC_BASE_API}`,
    headers: {
      Authorization: `Bearer ${accessToken}`,
    },
    credentials: "include",
  });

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

  const client = new ApolloClient({
    link: ApolloLink.from([errorLink, uploadLink]),
    cache: GLOBAL_STATE,
  });

  return (
    <>
      <ApolloProvider client={client}>{props.children}</ApolloProvider>
    </>
  );
}

```

## Recoil
- 전역 변수의 활용
>accessToken, refreshToken, 유저정보를 저장하는 곳으로 사용하였습니다. `Duplicate atom key` 에러가 발생하였는데, 해당 이슈의 대한 글들이 많았고 그에 대한 대응 책으로 `RecoilEnv.RECOIL_DUPLICATE_ATOM_KEY_CHECKING_ENABLED = false`이 추가되었다고하여 세팅을 같이 해주었습니다.
```jsx
RecoilEnv.RECOIL_DUPLICATE_ATOM_KEY_CHECKING_ENABLED = false;

export const accessTokenState = atom({
  key: "accessTokenState",
  default: "",
});

export const restoreAccessTokenLoadable = selector({
  key: "restoreAccessTokenLoadable",
  get: async () => {
    const newAccessToken = await getAccessToken();
    return newAccessToken;
  },
});

export const userInfomation = atom<IUser[]>({
  key: "userInfomation",
  default: [],
});
```

## 🤔 GraphQl / Recoil 같이 사용하게 된 이유
- 최적화를 위한 라이브러리의 선택
>오버페칭 / 언더페칭 문제를 해결하고, 새로운 값이나 수정된 값을 API로 보내고 다시 받아오지 않아 DISK I/O가 발생하지 않는 점때문에 최적화를 위해 사용하게 되었습니다.  
- 전역값을 저장 할 수 있는 곳이 필요
>다른 전역값을 저장하는 라이브러리도 많지만, 사용성이 좋고 불필요한 기능이 없으며 기존에 널리 사용되고 있었던 Recoil을 GraphQl을 보좌하는 라이브러리로 선택하여, 공통값들을 저장하였습니다.