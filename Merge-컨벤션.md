## 미리 알아두기

브랜치 관리는 `github flow` 방식(관련 wiki 참고)을 취하기 때문에, 다음 두 가지 경우에 `merge commit`이 발생합니다.

`upstream/feature-기능` :point_left: `local/branch` 

`upstream/main` :point_left:  `upstream/feature-기능` 

<br>

## merge message 컨벤션

| where :point_left: where | 제목 | 내용 |
| :---: | --- | --- |
|`upstream/feature-기능` :point_left: `local/branch` | Merge TO upstream/feature-기능 FROM local | 첫 줄 : pull request #PR번호 from 저장소이름/브랜치<br>(한 줄 비우고)<br>이후 : PR 메시지 |
|`upstream/main` :point_left:  `upstream/feature-기능` | Merge TO upstream/main FROM upstream/feature-기능 | 첫 줄 : pull request #PR번호 from 저장소이름/브랜치<br>(한 줄 비우고)<br>이후 : 배포 버전 (줄 바꿈), PR 메시지 |

<br>

## 관련 이슈

[이슈 링크](https://github.com/wanted-pre-onboarding-side-project/habit-tracker/issues/25)
