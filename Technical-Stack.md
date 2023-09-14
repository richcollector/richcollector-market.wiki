## Next.js <img src="https://img.shields.io/badge/Next.js-12.1.0-%2361DAFB" />

- 프로젝트가 통계 형식으로, 특정 부분만 다시 그리는 작업이 많을 것 같아서 SPA에 적합한 라이브러리를 고민했습니다.
- 통계적으로 수치를 보여주는 그래프를 표현하다 보니, 초기 로딩 속도가 걸려도 UI변화에 적합한 React를 선택했습니다.

## Eslint <img src="https://img.shields.io/badge/Eslint-8.49.0-%23646CFF" />
- 문법 규칙을 일관성 있게 작성하고 코드 오류를 최소화 하기 위하여 선택하였습니다.

## Prettier <img src="https://img.shields.io/badge/Prettier-3.0.3-%23FF4154" />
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

## Typescript<img src="https://img.shields.io/badge/Tyscript-4.9.5-%23764ABC" />
- 정확한 값과 버그를 초기에 잡을 수 있어서 필수로 선택했습니다.
- 유연하지만, 너무 유연하지 않게 차트 라이브러리에서 전달되는 값들은 any로 처리 그 외의 값은 type을 명시하였습니다.

## Emotion <img src="https://img.shields.io/badge/EMOTION-11.11.0-%23CC6699" />
- styled components보다 근소하게 더 용량이 작았습니다.
- css props로 의존하기 때문에 styled components보다 네이밍이 간단했습니다.
- 객체 스타일을 쉽게 다룰 수 있습니다.
- 이유들 중에서 객체 스타일을 쉽게 다룰 수 있고, 네이밍이 간단하여 개발에 더욱 집중할 수 있다고 생각하여, Emotion을 선택했습니다.

## GraphQl<img src="https://img.shields.io/badge/GraphQl-3.7.16-%238D6748" />
- 