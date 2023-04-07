## 어느 경우의 merge를 뜻하는가?

브랜치 관리는 `github flow` 방식(관련 wiki 참고)을 취하기 때문에 다음 두 가지 경우에 `merge commit`이 발생합니다.

`upstream/feature-기능` :point_left: `local/branch` 

`upstream/main` :point_left:  `upstream/feature-기능` 

<br>

## 참조 이슈

[이슈 링크](https://github.com/wanted-pre-onboarding-side-project/habit-tracker/issues/25)

<br>

## 이렇게 해요!

#### 1. `upstream/feature-기능` :point_left: `local/branch` 

**제목**

Merge TO upstream/feature-기능 FROM local

**내용**

첫 줄 : pull request #PR번호 from 저장소이름/브랜치

(한 줄 비우고)

이후 : PR 메시지

#### 2. `upstream/main` :point_left:  `upstream/feature-기능` 

**제목**

Merge TO upstream/main FROM upstream/feature-기능

**내용**

첫 줄 : pull request #PR번호 from 저장소이름/브랜치

(한 줄 비우고)

이후 : 배포 버전 (줄 바꿈), PR 메시지