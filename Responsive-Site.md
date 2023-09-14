## 🤔 전체적인 사이즈 설정
- PC
>요즘은 화면이 점차 커지고 있어, 최소 사이즈는 1024px로 최대사이즈를 1320px로 잡았습니다.
- 테블릿
>PC와 휴대폰 사이즈의 사이로 사이즈를 잡았습니다.
- 휴대폰
>767px 이하로 사이즈를 잡았습니다.
```jsx
export const [Phone, Monitor] = [768, 1024];
```
- 레이아웃
>Header, Footer, Component로 이루어진 레이아웃을 잡았으며, isHidden값으로 로그인과 회원가입시 불필요한 레이아웃은 나타나지 않도록 설정하였습니다.
```jsx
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
```

## 🎎 로그인 / 회원가입
- 많은 내용이 필요?
>불필요한 레이아웃은 없애고, 필요한 부분만 표현하였습니다.

## 🔥 메인페이지
- Floating Menu 위치
>화면이 달라질 때마다 보여지는 공간이 제한되기에 Floating 메뉴를 어떻게 어디까지 표현을 할지 고민을 많이하였습니다. PC버전일 때에만 정보를 제공하고, 그 외의 사이즈에서는 사라지게 하여, 조금 더 좁은 화면에서 간단하게 보이도록 하였습니다. 

## ✨ 마이페이지
- 나의 정보를 어떻게 보여줘야 할까?
>처음 PC사이즈로 정보를 보여줄때는 마이페이지 바로 옆에 info를 메뉴로 빼두어 표현하였습니다. 하지만, 사이즈에 따른 반응형으로 만들 시 이 위치를 계속 같은 곳으로 두면, 화면에서 전달 할 수 있는 정보가 제한 되었습니다. 그래서 Header과 같은 형태로 밑에 두어 간단 하게 접근만 할 수 있게 만들었습니다.