---
name: project-prompt-ingest
description: Capture, move, save, ingest, and archive project prompt source records and added data in the central project_wiki LLM Wiki using RAW for pre-ingest source records, WIKI for ingested Markdown outputs, and ARCHIVE for source records moved after successful ingest. For prompt/raw save requests, save the user's prompt request text and resulting work progress as a timestamp-prefixed Markdown file in RAW, then by default immediately ingest that new RAW file into WIKI and move the completed source record to ARCHIVE unless the user explicitly asks for RAW-only storage or deferred ingest. In a new computer or operating environment, ask once for the project_wiki root storage path before creating RAW/WIKI/ARCHIVE files. Before saving a prompt to RAW, ask exactly once why it should be saved, then store the answer in my_note and body ## my_note; do not ask a second intent/opinion question. For wiki generation or ingest requests against existing RAW files, inspect target RAW files first and ask for the missing intent before proceeding when collectionPurpose, frontmatter my_note, and body ## my_note are absent or empty. Use when the user says or implies Korean/English commands such as "raw 저장", "raw 이동", "raw로 이동", "raw로 보내", "raw에 저장", "원본 저장", "원본 이동", "프롬프트 저장", "프롭프트 저장", "프롬프트 이동", "프롬프트 raw 저장", "프롬프트 raw 이동", "prompt 저장", "prompt move", "prompt result 저장", "AI 결과 저장", "요청과 결과 저장", "wiki 생성", "위키 생성", "Wiki 생성", "ingest 실행", "인제스트 실행", or asks to preserve confirmed project documents, prompt requests, prompt outputs, model responses, decisions, work progress, or reusable AI work into RAW, ingest RAW contents into WIKI pages, and move completed source records to ARCHIVE.
---

# Project Prompt Ingest

## Overview

프로젝트의 프롬프트 원소스와 추가 데이터를 `project_wiki/RAW/`에 저장하거나 이동하고, 저장 요청은 기본적으로 곧바로 `project_wiki/WIKI/` ingest 결과 md 생성과 `project_wiki/ARCHIVE/` 이동까지 완료한다. 기본 목적지는 특정 절대경로가 아니라 현재 운영 환경에서 대장이 최초 1회 확인한 `project_wiki` 루트다.

## Trigger Routing

사용자 요청에 아래 표현이 포함되면 이 스킬을 사용한다.

| 표현 | 처리 |
| --- | --- |
| `raw 저장`, `raw에 저장`, `raw로 보내` | 원본을 복사해 `RAW/` 원소스 파일을 만든 뒤 즉시 `WIKI/` md 생성과 `ARCHIVE/` 이동까지 수행 |
| `raw 이동`, `raw로 이동` | 원본을 `RAW/`로 옮기되 외부 원본 제거 전 대장 확인 |
| `프롬프트 저장`, `프롭프트 저장`, `prompt 저장` | 저장 이유를 한 번만 물어 `my_note`에 기록하고, 대장의 프롬프트 요청 글과 작업 진행내용을 `RAW/` 원소스로 저장한 뒤 즉시 `WIKI/` md 생성과 `ARCHIVE/` 이동까지 수행 |
| `프롬프트 이동`, `prompt move` | 프롬프트 기록을 `RAW/`로 옮기되 외부 원본 제거 전 확인 |
| `wiki 생성`, `위키 생성`, `ingest 실행` | `RAW/` 원소스의 `my_note` 의도를 확인한 뒤 ingest해 `WIKI/` md 생성 후 `ARCHIVE/`로 이동 |
| `ingest`, `인제스트`, `위키화` | `WIKI/` md 생성 후 완료 원소스를 `ARCHIVE/`로 이동 |

## Workflow

1. `project_wiki/AGENTS.md`가 있으면 먼저 읽고 로컬 규칙을 따른다.
2. 새 컴퓨터 또는 새 운영 환경에서 저장 기준 경로가 아직 확정되지 않았다면 대장에게 최초 1회 `project_wiki` 루트 경로를 묻는다.
3. 대상 자료가 확정 산출물인지 확인한다. 불명확하면 대장에게 짧게 확인한다.
4. 민감 정보, `.env`, 키, 비공개 고객 정보가 포함됐는지 점검한다.
5. 저장인지 이동인지 구분한다. 이동은 원본 제거가 포함될 수 있으므로 삭제 전 반드시 대장 확인을 받는다.
6. 프롬프트 요청과 결과를 저장하는 경우, `RAW/`에 저장하기 전에 대장에게 저장 이유를 한 번만 묻는다. 이미 요청문에 저장 이유가 있으면 별도 질문 없이 그 내용을 사용한다.
7. `프롬프트 저장`, `raw 저장` 요청으로 raw-source Markdown을 만들 때는 대장이 프롬프트로 요청한 글과 그에 따른 작업 진행내용을 함께 기록한다.
8. raw-source Markdown을 `RAW/`에 생성한다. 파일명은 날짜와 시간을 먼저 적은 `YYYY-MM-DD-HHMM-{project-slug}-{artifact-slug}.md` 형식을 쓴다.
   - 세부 구분은 하위 폴더가 아니라 frontmatter의 `artifactType`, `category`, `tags`로 기록한다.
   - 프로젝트 문서: `artifactType: project-doc`, `category: Project Docs`
   - 프롬프트 결과: `artifactType: prompt-result`, `category: Prompt Results`
   - 의사결정: `artifactType: decision`, `category: Decisions`
   - 회의: `artifactType: meeting`, `category: Meetings`
   - 조사: `artifactType: research`, `category: Research`
   - 외부 클리핑: `artifactType: clipping`, `category: External Clippings`
9. 저장 이유 답변은 `my_note`, `## my_note`에 기록한다. `collectionPurpose`가 필요하면 같은 값을 보조로 복제하되, 추가 질문은 하지 않는다.
10. 대장의 프롬프트 요청 글은 `## Prompt Request`에, 작업 진행내용은 `## Work Progress`에 기록한다.
11. 원문은 반드시 `## Original Content` 아래에 보존한다.
12. `프롬프트 저장`, `프롭프트 저장`, `prompt 저장`, `raw 저장` 요청으로 새 RAW 파일을 만든 경우에는 그 새 파일을 즉시 ingest 대상으로 삼는다. 단, 사용자가 `RAW에만 저장`, `ingest 대기`, `위키 생성은 나중에`처럼 명시하면 `RAW/`에 queued 상태로 남긴다.
13. 사용자가 `wiki 생성`, `위키 생성`, `ingest 실행`처럼 요청하고 대상 파일을 지정하지 않으면 `RAW/`의 처리 가능한 파일 전체를 ingest 대상으로 삼는다.
14. `.gitkeep`, `.DS_Store`, 숨김 파일, 디렉터리는 ingest 대상에서 제외한다.
15. 대상 raw에 `collectionPurpose`, frontmatter `my_note`, 본문 `## my_note`가 모두 없거나 비어 있으면 ingest를 진행하지 말고 대장에게 저장 의도와 Wiki에 반영할 관점을 묻는다.
16. 대장이 답하면 `## Original Content`는 수정하지 않고, 가능한 경우 frontmatter의 `collectionPurpose`, `my_note`와 본문의 `## my_note`에 답변을 기록한 뒤 ingest를 재개한다. 여러 파일이면 파일별 의도 또는 공통 의도인지 확인한다.
17. 저장 트리거 또는 ingest 요청이면 관련 Wiki md를 `WIKI/`에 생성 또는 업데이트하고, 대장의 저장 의도와 의견을 Wiki 요약, 결정, 활용 제안, Open Question에 반영한다.
18. WIKI md의 `source`는 ingest 완료 후 이동될 `ARCHIVE/` 원소스 경로를 가리키게 한다.
19. ingest가 성공하면 처리한 원소스를 `RAW/`에서 `ARCHIVE/`로 이동한다. 같은 이름이 있으면 덮어쓰지 않고 `-v2`, `-v3` 이름을 사용한다.
20. `index.md`, `log.md`, 작업한 프로젝트의 `docs/work_history.md`, `project_wiki/docs/work_history.md`가 있으면 작업 기록을 남긴다.

## Required Safety Rules

- RAW는 ingest 전 원소스 대기 저장소다. 기존 raw를 덮어쓰지 않는다.
- 저장 트리거로 만든 RAW 원소스는 기본적으로 즉시 ingest한 뒤 `ARCHIVE/`로 이동하므로, 정상 완료 후 `RAW/`에 계속 남겨두지 않는다.
- WIKI는 ingest 결과 md 저장소다.
- ARCHIVE는 ingest 완료 후 이동된 원소스 저장소다. 기존 archive 파일을 덮어쓰지 않는다.
- 같은 자료의 새 버전은 `-v2`, `-v3`처럼 새 파일로 저장한다.
- 외부 원본 제거, 민감 파일 수정은 대장 확인 없이 하지 않는다. 단, 저장 트리거 또는 ingest 절차에서 `RAW/` 원소스를 `ARCHIVE/`로 이동하는 것은 완료 절차로 수행한다.
- git commit과 push는 대장이 명시적으로 요청할 때만 한다.

## References

세부 frontmatter와 파일명 규칙이 필요하면 [raw-and-prompt-rules.md](references/raw-and-prompt-rules.md)를 읽는다.
