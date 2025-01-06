## Github + Jira 활용 전략

효과적인 일정 관리를 위해 Github와 Jira를 함께 사용했습니다.

Github Actions를 활용해 Github - Jira 간의 자동화 프로세스를 구축했습니다.

<br>

### 🤖 Github - Jira 자동화 프로세스

#### Github Actions로 배치 스크립트 작성

Github에서 Issue를 생성하면 ➡️ Jira 티켓으로 생성되는 스크립트입니다.

```yaml
name: Create Jira issue # 1
on: # 2
  issues:
    types: [opened]
jobs: # 3
  create-issue: # 4
    name: Create Jira issue # 5
    runs-on: ubuntu-latest # 6
    steps: # 7
      - name: Login
        uses: atlassian/gajira-login@v3 # 8
        env:
          JIRA_BASE_URL: ${{ secrets.JIRA_BASE_URL }} # 9
          JIRA_API_TOKEN: ${{ secrets.JIRA_API_TOKEN }}
          JIRA_USER_EMAIL: ${{ secrets.JIRA_USER_EMAIL }}

      - name: Create Issue
        uses: atlassian/gajira-create@v3
        with:
          project: PROJ # 10 - 프로젝트 key
          issuetype: Task # 11 - 이슈 타입
          summary: '${{ github.event.issue.title }}'
          description: '${{ github.event.issue.html_url }}'
```

#### Jira에서 Automation 설정

<img width="800" alt="스크린샷 2025-01-06 15 44 14" src="https://github.com/user-attachments/assets/7666e3ff-c025-4350-b80f-1569f0546ec6" />

<br>

---

<br>

### 🙋‍♀️ Github - Jira 자동화 프로세스 실제 사용 방법

> (1) Github에서 이슈를 작성합니다.

<div style="margin-bottom: 30px;">
<img width="500" alt="스크린샷 2025-01-06 15 54 20" src="https://github.com/user-attachments/assets/ae7df5fe-6000-487e-a5f5-8f095d1e44bb" />
</div>

<br>

> (2) Jira에 자동으로 동일한 제목의 티켓이 생성됩니다. ➡️ 백로그의 티켓을 `'진행 중'`으로 상태를 변경합니다.

<div style="margin-bottom: 30px;">
<img width="400" alt="image" src="https://github.com/user-attachments/assets/a406426e-b446-49d3-94cd-b01c57e8f6c1" />
</div>

<br>

> (3) Github에 제목과 동일한 명칭의 브랜치가 생성됩니다.

브랜치명의 `Proj-128`은 Jira의 티켓 번호입니다. 이 번호를 통해 Github와 Jira에서 해당 브랜치의 작업 내용을 추적할 수 있습니다.

<div style="margin-bottom: 30px;">
<img width="364" alt="image" src="https://github.com/user-attachments/assets/4ddc7191-f180-492c-ae09-24007d68f55a" />
</div>

<br>

> (4) PR merge 이후 Jira의 티켓은 `'완료'` 상태로 변경되며, 브랜치는 자동으로 삭제됩니다.

<br>

---

<br>

## Git 규칙

### 🙏 기본적으로 Git flow를 따릅니다.

    Issue 기반의 작업 브랜치 ➡️ develop 브랜치 ➡️ main 브랜치

- **main 브랜치**
  - 배포용 브랜치
  - 최최최종 브랜치!
  - develop에서 main으로의 merge는 팀원 모두의 승인이 있어야 가능합니다.
- **develop 브랜치**
  - 로컬에서 정상 동작하는 코드만 merge된 개발 단계의 최종 브랜치
  - 평상 시에 main에 merge 하는 실수를 방지하기 위해 default 브랜치로 설정했습니다.
- **Issue 기반 작업 브랜치**
  - Jira에서 자동 생성한 작업 단위 브랜치
  - 반드시 develop 브랜치를 기반으로 생성합니다.
  - 각 팀원은 각자 작업 브랜치에서 개발한 후 develop 브랜치로 PR 합니다.
  - merge된 이후에는 자동 삭제됩니다.

<br>

### 🙏 Issue 작성은 필수입니다!

    - Issue 제목은 반드시 영어로!! 
    - Issue 목적에 맞는 헤더로 시작해주세요.

- Issue 작성은 하나의 브랜치에서 연관성 없는 여러 작업이 한꺼번에 이루어지는 것을 방지하며, 브랜치의 목적성을 명확하게 만들어줍니다.
- Jira에서 한글 제목을 인식하지 못 하기 때문에 Issue 제목은 반드시 영어로 작성되어야 합니다.
- 헤더는 [Commit 메시지의 헤더](https://github.com/Hanaro-OMNM/Hanasset-BE/wiki/%EA%B9%83%ED%97%88%EB%B8%8C-%EC%BB%A8%EB%B2%A4%EC%85%98#commit-%EB%A9%94%EC%8B%9C%EC%A7%80-%EA%B7%9C%EC%B9%99)를 참고해주세요~
- PR merge 이후 연관된 Issue도 함께 닫힐 수 있도록 Development에 브랜치를 연결하는 걸 권장합니다.

<br>

### 🙏 Commit은 작업 단위입니다.

    - 커밋 메시지에 Jira 번호를 함께 작성해주세요.
    - 메시지 작성은 한국어로~

- Issue가 잘 트래킹 될 수 있도록 커밋 메시지에 반드시 [Proj-127] 같이 Jira 번호를 명시해야 합니다!
- 커밋 단위에 대해서는 이렇다 하고 정해진 법칙은 없지만 기본적으로 하나의 작업에 대해 커밋하는 것이 일반적입니다. 
  - 추후 롤백이나 오류 트래킹에 활용되기 때문입니다.
  - 그렇다고 메소드 하나하나를 곧바로 커밋하는 게 아닌, 어느 정도의 기능이 완성되고 나서 커밋하는 수준으로 진행합니다. 
  - 기능 작업, 버그 수정, 기존 메소드 수정 등 서로 다른 여러 작업을 `feat: ~` 이런 식으로 하나의 커밋으로 통합하는 것은 자제해주세요~

<br>

### 🙏 PR 리뷰는 시간 낭비가 아닙니다.

    - PR 제목은 목적에 맞게 작성해주세요.
    - 반드시 두 명 이상의 리뷰가 진행되어야 합니다.
    - 질문은 자유롭게~

- PR은 반드시 두 명 이상에게 리뷰를 받아야 합니다.
  - 리뷰 예시

    <img width="500" alt="스크린샷 2025-01-06 16 56 29" src="https://github.com/user-attachments/assets/aff5fe8b-1f8a-423f-ae18-2a9a5deb4542" />
 
  - 적극적인 이모지 활용은 모두에게 힘이 됩니다.

    <img width="500" alt="스크린샷 2024-11-19 23 49 25" src="https://github.com/user-attachments/assets/e1736645-b7b4-4360-adc3-b93d5ed5fc0f" />


- 모르는 건 바로 물어봅시다.
- merge 이후에는 브로드캐스팅~