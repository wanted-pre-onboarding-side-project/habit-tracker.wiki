## Reference

- [참고 링크](https://ujuc.github.io/2015/12/16/git-flow-github-flow-gitlab-flow/)

## Branches

| name                     | use       | history               | Github merge type | examples                                |
| :---:                    | ---       | :---:                 | ---               | ---                                     |
| release                  | 배포      | (only) Branches merge | squash (2nd)      |
| main                     |           | all commits           | --no-ff (1st)     |
| feature-#issue-기능_이름 | 기능 개발 | all commits           | --no-ff (1st)     | feature-#30-header_controller_dashboard |
| hotfix-#issue-오류_이름  | 버그 해결 | all commits           | --no-ff (1st)     | hotfix-#31-prettier_unavailable         |
| setting-#issue-세팅_이름 | 환경 설정 | all commits           | --no-ff (1st)     |


## Rules

- `release`, `main`는 항상 최신 상태를 가집니다.
- `release`, `main`는 commit history 관리 차원에서 분리합니다.
- `main` :point_right: `release` PR, MERGE는 CI&CD로 자동화합니다.
    - squash 세부 규칙은 논의 예정
- 어떤 브랜치도 삭제하지 않습니다.
