# project-prompt-ingest-skill

이 저장소는 `project-prompt-ingest` 단일 스킬을 배포하기 위해 사용하던 기존 저장소다.

현재 전역 Wiki 운영 스킬은 새 통합 저장소인 `project-wiki-skills`를 기준으로 관리한다.

## 새 저장소

```text
https://github.com/bboman21/project-wiki-skills.git
```

새 저장소에는 다음 구성 요소가 함께 들어 있다.

- `project-prompt-ingest`: RAW 저장, WIKI 생성, ARCHIVE 이동
- `project-wiki-query`: 전역 WIKI 기반 질의 응답
- `project-plan-from-wiki`: WIKI 근거 기반 기획 초안 생성
- `project-wiki-maintenance`: status, reindex, lint, audit 운영 점검
- `scripts/project-wiki.mjs`: 전역 Wiki 운영 CLI

## 권장 설치

새 설치와 업데이트는 `project-wiki-skills` 저장소를 기준으로 진행한다.

```bash
git clone https://github.com/bboman21/project-wiki-skills.git
cd project-wiki-skills

mkdir -p ~/.codex/skills
cp -R project-prompt-ingest ~/.codex/skills/
cp -R project-wiki-query ~/.codex/skills/
cp -R project-plan-from-wiki ~/.codex/skills/
cp -R project-wiki-maintenance ~/.codex/skills/
```

## 호환성

기존에 이 저장소에서 설치한 `project-prompt-ingest` 스킬은 계속 사용할 수 있다. 다만 전역 Wiki 운영 기능 전체를 쓰려면 새 통합 저장소에서 나머지 스킬과 운영 CLI를 함께 설치하는 것을 권장한다.
