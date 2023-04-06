# habit-tracker wiki

## 사용 브랜치 전략 : Github Flow

- main은 항상 release 가능한 최신 상태를 가집니다.
- 필요한 브랜치를 만들고, 개발 완료 후 main에 `merge` 후 바로 삭제합니다.

- prefix
    - 기능 : feature<기능_이름>
    - 오류 : hotfix<오류_이름>
    - 설정 : setting<세팅_이름>

- [[참고 링크](https://ujuc.github.io/2015/12/16/git-flow-github-flow-gitlab-flow/)](https://ujuc.github.io/2015/12/16/git-flow-github-flow-gitlab-flow/)

 예시)

1. 팀레포/main에서 팀레포/feature<$$> 브랜치 생성
2. 각자 팀레포/feature<$$> 브랜치 기반으로 개인/feature<$$> 작업
3. 개인/feature<$$>작업 완료 후 팀레포/feature<$$> 로 pr 후 merge
4. 팀레포/feature<$$> => 팀레포/main 으로 pr 후 merge