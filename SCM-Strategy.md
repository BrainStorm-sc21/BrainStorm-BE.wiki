# 🖤 SCM Strategy

### 1. Branch

Branch를 나누는 시점 및 기준은 다음과 같습니다.

- Repository 생성 시 main (root) branch가 생성된다.
- Branch 생성 단위는 기능으로, 새로운 기능 개발 시작 시 branch를 나눈다.
    - 형태: feature_{feature name}

### 2. Merge

Merge 시점 및 기준은 다음과 같습니다.

- 유저 스토리 단위 기능 개발 완료 시, 기능 단위 branch를 main으로 PR
- 모든 공동 작업자의 코드 리뷰를 거쳐 main에 merge

### 3. Commit

- 하나의 backlog 단위로 commit 권장
- [Git Commit Convention](https://github.com/BrainStorm-sc21/BrainStorm-FE/wiki/Convention)

### 4. Pull Request

- 하나의 유저 스토리 기능 개발 완료 시 PR 요청
- 팀원들은 댓글로 코드 리뷰 진행 후 merge 여부 결정