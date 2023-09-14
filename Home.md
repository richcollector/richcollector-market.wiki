#### 👌 Richcollector Used Market에 대해서 간략하게 설명해주세요!
---

- 주어진 데이터로 chart를 표현하는 수치를 나타내고 있습니다.
- 버튼과 그래프를 클릭하여, 해당 지역의 데이터를 확인할 수 있도록 했어요! 
- 데이터를 versel로 배포하여, 따로 api로 받게 끔 만들었어요! 여러 구동 방식을 표현하고 싶었습니다.

> 자세한 내용은 [사용 설명서](https://github.com/richcollector/data-chart/wiki/%EC%82%AC%EC%9A%A9-%EC%84%A4%EB%AA%85%EC%84%9C) 문서를 확인해주세요.

#### ✅ 저를 소개할게요.
---

|                                                          |                                                                                                                                       |                                                                                     |
|:--------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------------:|
|   김태완<br/>[Logun](https://github.com/richcollector)   |   <img src="https://github.com/richcollector/issues-list/assets/104312779/8560d317-4714-449a-b699-32d71242272c" width="200px" />  | 안녕하세요, 개발자 김태완입니다.<br/><br/> ✌️ 분위기 좋은 곳과 예쁜 코드를 좋아합니다. |


#### 🚀 프로젝트는 어떻게 진행했나요?
---

- 프로젝트 전체 과정을 `GitHub` 내에서 관리하려고 노력했어요.
  - `Issue 등록 - Pull Request - CI/CD 동작 - 배포 완료` 과정을 따랐어요.
  - [GitHub](https://github.com/richcollector/data-chart), [GitHub Wiki](https://github.com/richcollector/data-chart/wiki), [GitHub Projects](https://github.com/users/richcollector/projects/5), [GitHub Actions](https://github.com/richcollector/data-chart/actions)
- 프로젝트를 만들어 보기 전 사전조사를 철저히 하고 싶었어요.
  - 다양한 chart 라이브러리, 사전 설정, React vs Next.js vs vite 등 사전에 생각을 많이하였습니다.
  - [chart 라이브러리](https://github.com/richcollector/data-chart/wiki/%EB%8B%A4%EC%96%91%ED%95%9C-chart-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC), [사전 설정](https://github.com/richcollector/data-chart/wiki/%EC%82%AC%EC%A0%84-%EC%84%A4%EC%A0%95), [React vs Next.js vs vite](https://github.com/richcollector/data-chart/wiki/React-vs-Next.js-vs-vite)
- 자동화를 하려고 노력했어요.
  - github actions로 CI/CD와 Issues 및 Pull Request의 Projets 자동 등록을 통해, 초기 작업에 시간이 들었지만 그 뒤로는 효자 역활을 했습니다.
  - [사전 설정](https://github.com/richcollector/data-chart/wiki/%EC%82%AC%EC%A0%84-%EC%84%A4%EC%A0%95)
- Test 코드로 버튼이 작동해야 CI/CD를 할 수 있게 했어요.
  - Jest와 Jest-Dom을 이용하여, button 클릭 시 행동들을 테스트하여 작동하지 않으면 CI/CD 배포를 하지 못하게 하였습니다.
  - [Test 코드의 작성](https://github.com/richcollector/data-chart/wiki/Test-%EC%BD%94%EB%93%9C%EC%9D%98-%EC%9E%91%EC%84%B1)