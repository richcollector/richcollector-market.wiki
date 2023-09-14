### Next.js <img src="https://img.shields.io/badge/Next.js-12.1.0-%2361DAFB" />
- 최적화라는 주제로 작업을 진행하고 싶었는데, 별도의 설정없이 기본적으로 세팅이 되어있는 프레임워크라 선택을 하였습니다.
- React로 작업을 할 때 초기 로딩속도가 아쉬웠는데, Next로 사용을 하면서 초기 로딩속도 부분이 많이 나아졌습니다.
- 중고마켓 특성상 Pre-rendering을 통해 미리 데이터가 랜더링된 페이지를 가져올 수 있게 하여 SEO에 좋은 점이 있습니다.

### Eslint <img src="https://img.shields.io/badge/Eslint-8.49.0-%23646CFF" />
- 문법 규칙을 일관성 있게 작성하고 코드 오류를 최소화 하기 위하여 선택하였습니다.

### Prettier <img src="https://img.shields.io/badge/Prettier-3.0.3-%23FF4154" />
- 코드 스타일 맞춤의 자동화를 위한 선택하였습니다.
```jsx
module.exports = {
  printWidth: 100, 
  singleQuote: true, 
  arrowParens: "avoid", 
  semi: true, 
  useTabs: true, 
  tabWidth: 2,
  trailingC
```

### Typescript<img src="https://img.shields.io/badge/Tyscript-4.9.5-%23764ABC" />
- 정확한 값과 버그를 초기에 잡을 수 있어서 필수로 선택했습니다.
- 유연하지만, 너무 유연하지 않게 차트 라이브러리에서 전달되는 값들은 any로 처리 그 외의 값은 type을 명시하였습니다.

### Emotion <img src="https://img.shields.io/badge/EMOTION-11.11.0-%23CC6699" />
- styled components보다 근소하게 더 용량이 작았습니다.
- css props로 의존하기 때문에 styled components보다 네이밍이 간단했습니다.
- 객체 스타일을 쉽게 다룰 수 있습니다.
- 이유들 중에서 객체 스타일을 쉽게 다룰 수 있고, 네이밍이 간단하여 개발에 더욱 집중할 수 있다고 생각하여, Emotion을 선택했습니다.

### GraphQl<img src="https://img.shields.io/badge/GraphQl-3.7.16-%238D6748" />
- 강력한 캐싱 기능과 최적화를 위한 언터패칭 / 오버패칭 문제를 해결할 수 있어 선택하였습니다.
- 자동으로 typescript 생성이 용이하여, 시간이 단축되었습니다.