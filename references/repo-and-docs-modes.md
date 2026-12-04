# Repo · docs 운영 모드

super-interview가 구현 전에 repo나 문서를 다루는 두 가지 예외 모드다. 둘 다 사용자가 명시적으로 요청할 때만 켜진다. 코드, 실행 가능한 스캐폴딩, 패키지 초기화는 여전히 금지된다.

## Greenfield repository bootstrap

사용자가 greenfield 프로젝트에서 "레포부터 만들까", "repo 먼저 파자", "GitHub 먼저 만들자"처럼 묻는 경우:
- 레포 생성 자체는 허용할 수 있다.
- 단, 구현 전 hard-gate는 그대로 유지한다.
- 허용 범위는 빈 repo, README/라이선스 같은 최소 메타데이터, `docs/super-interview/...` 설계 산출물 저장 공간까지다.
- 코드, 실행 가능한 스캐폴딩, 패키지 초기화, 프레임워크 선택은 spec 승인 전에는 하지 않는다.
- GitHub repo를 만들면 empty-repo default-branch pitfall을 피하기 위해 `main`을 README/license 등으로 먼저 초기화/푸시한 뒤 문서 브랜치나 spec 파일을 추가한다.
- 별도 docs branch(예: `docs/super-interview`)를 만들어 interview/spec만 누적한다.
- 첫 interview log에는 repo URL, baseline path/branch, repo-first 결정, 아직 미해결된 ambiguity를 기록한다.
- 사용자에게 repo 이름/visibility 같은 실제 결정 하나만 먼저 묻고, 설계 세부질문과 섞지 않는다.
- commit/push 여부는 별도 확인한다.

## Post-interview docs consolidation

사용자가 기존 super-interview 산출물이 있는 repo에서 "docs/ 만들자", "문서 정리하자", "docs로 빼자"처럼 요청하면, 새 인터뷰를 다시 시작하지 말고 기존 interview log를 baseline으로 문서-only 정리를 진행한다.

운영:
- 먼저 target repo/worktree/branch와 `docs/super-interview/interviews/*`를 확인한다.
- 이미 기록된 결정(예: CLI-first, trace artifact 기본 ON, canonical node/edge contract)을 일반 docs로 승격한다.
- 최소 문서 세트는 `docs/README.md`, `docs/architecture.md`, `docs/contracts.md`, `docs/cli.md`, `docs/testing.md` 정도로 충분하다.
- root `README.md`에는 docs index 링크만 추가한다.
- 코드, 패키지 초기화, 실행 가능한 스캐폴딩은 여전히 금지한다.
- 문서 안 로컬 링크와 JSON 예시는 커밋 전 검증한다.
- 이미 존재하는 interview log는 지우거나 요약 덮어쓰기하지 말고 `docs/super-interview/...`에 보존한 채 링크한다.
- push/PR은 사용자가 명시하지 않으면 하지 않는다.
