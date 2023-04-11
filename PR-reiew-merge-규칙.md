- PR 이후에 48시간 이내 1회 이상 리뷰와 응답(가능한 많이 하는 것을 권장)
- review하고 change request => PR제출자의 응답 => 응답에 따라 리뷰어가 resolve 또는 re-request
- 2회의 리뷰 과정 동안 응답이 만족스럽지 못할 경우 re-request resolve하지 않고 유지

- merge는 2차 리뷰 이후 최소 12시간 이후 진행(PR제출자에게 마지막 request에 응답 할 시간을 제공)
- merge 우선순위
  - 1순위 : 모든 change request resolved가 단 1개
  - 2순위 : 1순위 조건으로 merge되지 못할 경우 차선을 구두 논의로 결정. 이후 머리를 맞대고 resolved 되지 않은 change request를 live pair 코딩으로 해결(PR제출자가 키보드 잡기)
