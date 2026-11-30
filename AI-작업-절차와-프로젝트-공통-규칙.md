# AI 작업 절차와 프로젝트 공통 규칙

이 문서의 규칙을 사용하는 AI 도구의 프로젝트 지침에 반영합니다. 예를 들어 Codex는 `AGENTS.md`, Claude Code는 `CLAUDE.md`를 사용합니다. 팀원이 사용하는 스킬에도 같은 기준을 적용합니다. 프로젝트별 구현 기준은 저장소의 `docs/index.md`에서 확인합니다.

## 공통 스킬 설치

1. 아래 예시 중 팀에서 확정한 내용을 복사해, 사용하는 도구의 프로젝트 경로에 스킬별 `SKILL.md`로 저장합니다.

   두 도구를 모두 사용할 때의 저장소 구조입니다. 한 도구만 사용한다면 해당 지침 파일과 스킬 경로만 준비합니다.

   ```text
   프로젝트 루트/
   ├── AGENTS.md                       # Codex 프로젝트 지침
   ├── .agents/
   │   └── skills/
   │       ├── git-branch/SKILL.md
   │       ├── git-commit/SKILL.md
   │       ├── github-issue/SKILL.md
   │       └── github-pr/SKILL.md
   ├── CLAUDE.md                       # Claude Code 프로젝트 지침
   └── .claude/
       └── skills/
           ├── git-branch/SKILL.md
           ├── git-commit/SKILL.md
           ├── github-issue/SKILL.md
           └── github-pr/SKILL.md
   ```

2. 사용하는 도구에 맞는 예시를 프로젝트 루트의 지침 파일에 복사합니다.

   **Codex — `AGENTS.md`**

   ```markdown
   브랜치 이름 제안과 생성 전에는 `.agents/skills/git-branch/SKILL.md`를 읽고 따릅니다.
   커밋 메시지 작성과 커밋 전에는 `.agents/skills/git-commit/SKILL.md`를 읽고 따릅니다.
   GitHub Issue나 코멘트 작성·수정 전에는 `.agents/skills/github-issue/SKILL.md`를 읽고 따릅니다.
   Pull Request 초안 작성과 생성 전에는 `.agents/skills/github-pr/SKILL.md`를 읽고 따릅니다.
   ```

   **Claude Code — `CLAUDE.md`**

   ```markdown
   브랜치 이름 제안과 생성 전에는 `.claude/skills/git-branch/SKILL.md`를 읽고 따릅니다.
   커밋 메시지 작성과 커밋 전에는 `.claude/skills/git-commit/SKILL.md`를 읽고 따릅니다.
   GitHub Issue나 코멘트 작성·수정 전에는 `.claude/skills/github-issue/SKILL.md`를 읽고 따릅니다.
   Pull Request 초안 작성과 생성 전에는 `.claude/skills/github-pr/SKILL.md`를 읽고 따릅니다.
   ```

3. 아래 예시는 출발점입니다. 더 나은 방법이 있으면 각자 사용하는 도구와 작업 방식에 맞게 자유롭게 바꿔 적용합니다.

## 공유용 스킬 예시

### git-branch

작업 브랜치의 이름만 보고도 변경 종류와 관련 이슈를 알 수 있게 합니다. 이미 같은 작업을 시작했다면 기존 브랜치를 확인하고, 새로 만드는 경우에는 프로젝트에서 정한 기준 브랜치에서 시작합니다.

```markdown
---
name: git-branch
description: Git 브랜치 이름을 제안하거나 요청 범위에서 새 작업 브랜치를 만들 때 사용한다.
---

- 확인된 관련 Issue가 있으면 `<종류>/<이슈번호>-<영문-요약>`을 사용한다. 예시는 `feat/1-jpa-setup`이다.
- 관련 Issue가 없으면 `<종류>/<영문-요약>`을 사용한다. 예시는 `docs/readme-setup`이다.
- 종류는 `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore` 중 작업 목적에 맞게 고른다. 영문 요약은 소문자로 쓰고 여러 단어를 하이픈으로 연결한다.
- 브랜치를 만들기 전에 기준 브랜치 또는 커밋을 확인한다. 동일 이름의 브랜치가 있으면 같은 작업인지 확인한 후 재사용한다.
```

### git-commit

커밋 기록에서 어떤 변경이 어떤 이슈에 속하는지 찾기 쉽게 합니다. 실제 변경 내용을 보고 타입과 요약을 정하고, 커밋을 만들 때는 스테이징된 파일이 이번 작업 범위에 맞는지 확인합니다.

```markdown
---
name: git-commit
description: Git 커밋 메시지 작성과 승인된 커밋의 생성 및 확인에 사용한다.
---

- 첫 줄은 `<타입>: #<이슈번호> <한국어 요약>` 형식으로 쓴다. 관련 Issue가 없으면 번호를 생략한다.
- 예시는 `feat: #24 대시보드 스케줄 작성`, 이슈가 없는 경우 `docs: README 작성`이다.
- 타입은 `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore` 중 고른다. 상세 내용은 첫 줄 아래 빈 줄을 두고 `- ` 목록으로 쓴다.
- 요청 범위에 해당하는 스테이징 내역만 커밋한다. `Co-Authored-By:` 트레일러는 대소문자 변형을 포함해 추가하지 않는다.
- 커밋 직후 `git log -1 --format=%B`로 실제 메시지를 확인한다. 해당 트레일러가 있으면 Push 전에 사용자에게 알린다.
```

### github-issue

담당자가 무엇을 구현해야 하고 언제 완료로 볼 수 있는지 합의하는 데 씁니다. 같은 작업이 이미 등록되어 있으면 해당 이슈에 내용을 모읍니다. 새 이슈를 작성할 때는 팀에서 정한 템플릿과 레이블이 있으면 그 기준을 적용합니다.

```markdown
---
name: github-issue
description: GitHub Issue 또는 Issue 코멘트의 초안 작성과 승인된 게시 및 수정에 사용한다.
---

- 대상 저장소와 Issue를 확인한다. 같은 작업의 열린 Issue가 있으면 재사용한다.
- 제목으로 작업을 식별할 수 있게 쓰고, 본문에 기대 동작, 범위, 확인 가능한 완료 조건을 적는다. 관련 설계는 링크한다.
- 코멘트에는 결정, 변경 범위 또는 검증 결과를 적는다. 도구 서명은 생략한다.
- 요청 범위에서 로그인된 `gh`로 게시·수정한다. 여러 줄 본문은 `--body-file`로 전달하고 게시 후 내용과 URL을 확인한다.
```

### github-pr

리뷰어가 변경 범위와 검증 결과를 빠르게 파악하고 병합 여부를 판단할 수 있게 합니다. 팀에서 정한 PR 템플릿이 있으면 그 양식에 실제 검증 결과를 적습니다. 이번 병합으로 이슈 전체가 끝나는지 확인해 자동 종료 여부를 정합니다.

```markdown
---
name: github-pr
description: GitHub Pull Request의 제목과 본문을 작성하거나 승인된 PR을 생성할 때 사용한다.
---

- 저장소와 기준·작업 브랜치의 변경 범위를 확인한다. 같은 Head와 Base의 열린 PR이 있으면 재사용한다.
- 제목은 `<타입>: <한국어 변경 요약>` 형식으로 쓴다. 타입은 `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore` 중 고른다.
- 본문은 `## 변경 사항`과 `## 검증`으로 작성한다. 영향 범위, 실제 실행한 검증과 결과, 검증하지 못한 항목의 사유를 기록한다.
- 병합으로 Issue의 완료 조건을 모두 충족하고 자동 종료가 적절하면 `Closes #이슈번호`를 쓴다. 일부 범위라면 `관련 이슈: #이슈번호`로 연결한다.
- 게시 권한이 있으면 `gh pr create --body-file`을 사용하고 URL과 Head·Base를 확인한다. 초안, PR 게시, Push와 Merge는 각각 요청 범위에 따른다.
```

## 명세 주도 개발(SDD) 작업 절차

승인된 명세를 구현, 테스트, PR 리뷰의 공통 기준으로 사용합니다.

1. 연결된 Issue의 본문과 최신 코멘트, 관련 설계 문서, 코드 컨벤션과 테스트를 확인합니다. 구현 전에 Issue에 작업 범위, 기대 동작, 검증 가능한 인수 조건을 명시합니다. API 계약이나 DB 제약처럼 설계 문서가 기준인 항목은 해당 문서를 참조합니다. 담당 개발자가 명세를 검토하고 확정합니다.
2. 명세가 확정되면 변경할 부분과 인수 조건별 검증 방법을 정리합니다. 최신 `main`에서 작업 브랜치를 만들고, 이어서 작업할 때는 기존 브랜치를 사용합니다. `main`에 직접 작업하거나 커밋하지 않습니다.
3. 요청 범위 안에서 기존 패턴을 우선 사용합니다. 요구사항이 충돌하거나 기존 설계를 바꿔야 하면 팀과 먼저 합의하고, 합의 내용을 관련 설계 문서나 Issue에 반영한 뒤 구현합니다. 다른 팀원의 미커밋 변경을 보존하고, 비밀번호·토큰·API 키를 소스 코드, 로그, 커밋에 남기지 않습니다.
4. PR 작성 전에 변경 범위에 맞는 빌드와 테스트를 실행합니다. 담당 개발자는 정상·실패 동작을 인수 조건에 대조해 직접 확인하고, AI가 작성한 테스트가 해당 조건을 실제로 검증하는지 살핍니다.
5. 커밋 전 차분과 스테이징 목록을 확인합니다. AI는 팀원이 요청한 범위에서 커밋, 푸시, PR 작성을 수행합니다. PR에는 Issue 번호, 변경 내용, 인수 조건별 검증 결과와 실행하지 못한 검증 항목을 기록합니다.
6. 리뷰어는 코드와 검증 결과를 명세에 대조합니다. 팀 리뷰와 필수 검사를 통과하고 담당 팀원의 승인을 받은 뒤 병합합니다. AI 리뷰를 활용했다면 팀원이 지적 사항의 반영 여부를 판단하고, 수정된 동작을 다시 검증합니다.

```mermaid
flowchart TD
    Start(["Issue 확인"]) --> Spec["작업 범위와 인수 조건 작성·보완"]
    Spec --> SpecReview{"담당 개발자가 명세를 확정했나요?"}
    SpecReview -->|보완 필요| Spec
    SpecReview -->|확정| Plan["검증 방법 정리 및 작업 브랜치 준비"]
    Plan --> Implement["구현·수정"]
    Implement -->|설계 변경이 필요하면 팀과 합의| Spec
    Implement --> Verify["빌드·테스트 및 인수 조건 직접 확인"]
    Verify --> Acceptance{"인수 조건을 충족했나요?"}
    Acceptance -->|수정 필요| Implement
    Acceptance -->|충족| PR["PR 작성 또는 갱신<br/>인수 조건별 검증 결과 기록"]
    PR --> Review{"팀 리뷰·필수 검사 통과 및 승인?"}
    Review -->|수정 요청| Implement
    Review -->|통과·승인| Done(["병합 완료"])
```

사람이 직접 진행하는 Git·GitHub 절차는 [[작업 순서]]를 참고합니다.
