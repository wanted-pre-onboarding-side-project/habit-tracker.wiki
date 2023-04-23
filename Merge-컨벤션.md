## 관련 논의

[이슈 링크](https://github.com/wanted-pre-onboarding-side-project/habit-tracker/issues/25)

## 미리 알아두기

브랜치 관리는 `github flow` 방식(관련 wiki 참고)을 취하기 때문에, 다음 두 가지 경우에 `merge commit`이 발생합니다.

`upstream/feature-기능` :point_left: `local/branch`

`upstream/main` :point_left: `upstream/feature-기능`

## merge message 컨벤션

|               where :point_left: where               | 제목                                              | 내용      |
| :--------------------------------------------------: | ------------------------------------------------- | --------- |
| `upstream/feature-기능` :point_left: `local/branch`  | Merge TO upstream/feature-기능 FROM local         | 예시 참고 |
| `upstream/main` :point_left: `upstream/feature-기능` | Merge TO upstream/main FROM upstream/feature-기능 | 예시 참고 |

## 예시

`upstream/feature-기능` :point_left: `local/branch`

```
Merge TO upstream/feature-header_controller_dashboard FROM local
------
- Merge pull request #43 from greyHairChooseLife/feat
- This merge close #30

---

#40 #42 #43 중 best practice로 선정
- 짜임새 있는 파일 구조와, 코드 구성
- merge 전에 리팩터링 할 코드 양이 적음
```

`upstream/main` :point_left: `upstream/feature-기능`

```
Merge TO upstream/main FROM upstream/feature-header_controller_dashboard
------
[기능 추가]
#30
헤더, 컨트롤러, 대쉬보드

[코드 리뷰]
#40, #42, #43
팀원들이 각자 #30 ISSUE의 요구 사항들에 대한 기능들을 개발하였고 코드 리뷰를 통해 피드백을 주고 받았습니다.

[리팩터링]
- css: 컴포넌트에 적용되는 css를 모듈화하기 위해 css module 사용
- date util: 두 가지 기능을 하는 함수 분리, dayjs 라이브러리의 api를 활용하는 방식으로 바꿈
- interface: declaration 기능을 사용하지 않기 때문에 파일명들을 .d.ts => .ts로 변경
```

`upstream/main` :point_left: `upstream/hotfix-기능`

```
Merge TO upstream/main FROM upstream/hotfix-prettier_unavailable
------
[#31] 프리티어 설정 파일이 존재하나 적용되지 않음

파일명을 .prettier => .prettierrc.json로 변경하여 프리티어가 동작하도록 함
ref https://prettier.io/docs/en/configuration.html
```