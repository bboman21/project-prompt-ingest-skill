# Raw와 프롬프트 저장 규칙

## 저장 위치

- ingest 전 프롬프트 원소스와 추가 데이터는 `project_wiki/RAW/`에 저장한다.
- ingest로 컴파일한 md 파일은 `project_wiki/WIKI/`에 저장한다.
- ingest가 완료된 원소스는 `project_wiki/RAW/`에서 `project_wiki/ARCHIVE/`로 이동한다.
- 새 컴퓨터 또는 새 운영 환경에서 `project_wiki` 루트가 아직 확정되지 않았다면 저장 작업 전에 대장에게 최초 1회 저장 기준 경로를 묻는다.
- `raw 저장`과 `프롬프트 저장` 요청은 기본적으로 RAW 파일 생성 직후 WIKI 생성과 ARCHIVE 이동까지 수행한다.
- 문서 유형별 하위 폴더를 만들지 않는다. `artifactType`, `category`, `tags`로 분류한다.

## 프롬프트 저장 전 질문

- 프롬프트 요청과 결과를 `RAW/`에 저장하기 전에는 대장에게 저장 이유를 한 번만 묻는다.
- 권장 질문: "이 프롬프트를 어떤 이유로 저장할까요?"
- 답변은 `my_note`, `## my_note`에 기록한다.
- `collectionPurpose`가 필요하면 `my_note`와 같은 값을 보조로 복제한다. 이를 위해 추가 질문을 하지 않는다.
- 사용자가 이미 저장 이유를 요청문에 포함했다면 별도 질문 없이 그 내용을 사용한다.
- ingest 시 대장 의견은 Wiki의 요약, 결정, 활용 제안, Open Question에 반영한다.
- `프롬프트 저장`, `raw 저장` 요청으로 생성하는 raw 문서에는 대장이 프롬프트로 요청한 글과 그에 따른 작업 진행내용을 함께 저장한다.
- 프롬프트 저장으로 새 RAW 파일을 만든 뒤에는 대장이 `RAW에만 저장` 또는 `ingest 대기`를 명시하지 않는 한 그 파일을 즉시 ingest한다.

## Wiki 생성 전 의도 확인

- `wiki 생성`, `위키 생성`, `ingest 실행` 요청 시 대상 RAW 파일을 먼저 확인한다.
- 대상 RAW에 `collectionPurpose`, frontmatter `my_note`, 본문 `## my_note`가 모두 없거나 비어 있으면 WIKI md를 만들지 말고 대장에게 저장 의도와 Wiki에 반영할 관점을 묻는다.
- 권장 질문: "이 RAW 자료를 어떤 의도로 Wiki에 반영할까요? 나중에 어떤 관점으로 활용되면 좋을까요?"
- 여러 RAW 파일이 동시에 대상이면 파일별 의도인지 공통 의도인지 확인한다.
- 대장이 답하면 `## Original Content`는 수정하지 않고, 가능한 경우 frontmatter의 `collectionPurpose`, `my_note`와 본문의 `## my_note`에 답변을 기록한 뒤 ingest를 진행한다.

## Ingest 완료 처리

- 대장이 직접 `RAW/`에 데이터를 저장한 뒤 `wiki 생성`, `위키 생성`, `ingest 실행`이라고 요청하면 `RAW/`의 처리 가능한 파일 전체를 ingest 대상으로 삼는다.
- `raw 저장` 또는 `프롬프트 저장`으로 새로 만든 RAW 파일은 그 새 파일만 즉시 ingest 대상으로 삼는다.
- 특정 파일이나 파일명을 지정한 경우에는 지정된 원소스만 처리한다.
- `.gitkeep`, `.DS_Store`, 숨김 파일, 디렉터리는 ingest 대상에서 제외한다.
- `WIKI/` md 생성 또는 업데이트가 성공한 뒤에만 원소스를 `ARCHIVE/`로 이동한다.
- WIKI md의 `source`는 최종 `ARCHIVE/` 경로를 가리키게 한다.
- `ARCHIVE/`에 같은 이름이 있으면 덮어쓰지 않고 `-v2`, `-v3` 파일명을 사용한다.
- 이동 시 `## Original Content`는 수정하지 않는다. 필요한 경우 frontmatter의 `ingestStatus`만 `ingested`로 갱신할 수 있다.

## Raw Source 공통 frontmatter

```yaml
---
type: raw-source
aliases: []
description: "English 1-2 sentence routing summary."
author:
  - "{author-wiki-link}"
date created: YYYY-MM-DDTHH:mm
date modified: YYYY-MM-DDTHH:mm
date captured: YYYY-MM-DDTHH:mm
tags:
  - raw-source
sourceProject: "{project-slug}"
sourcePath: "{original-path-or-chat-reference}"
sourceCommit:
sourceHash:
artifactType: project-doc | prompt-result | decision | meeting | research | clipping
artifactStatus: confirmed
category: Project Docs | Prompt Results | Decisions | Meetings | Research | External Clippings
collectionPurpose: "my_note와 같은 값 복제 가능"
my_note: "프롬프트 또는 raw를 저장하는 이유"
sensitivity: public | internal | private | sensitive
ingestStatus: queued | ingested
date ingested:
---
```

## Prompt Result 템플릿

```markdown
---
type: raw-source
aliases:
  - "{prompt-name}"
description: "Prompt request and model result captured for reuse in project planning and prompt engineering."
author:
  - "{author-wiki-link}"
date created: YYYY-MM-DDTHH:mm
date modified: YYYY-MM-DDTHH:mm
date captured: YYYY-MM-DDTHH:mm
tags:
  - raw-source
  - prompt-result
sourceProject: "{project-slug}"
sourcePath: "{original-path-or-chat-reference}"
sourceCommit:
sourceHash:
artifactType: prompt-result
artifactStatus: confirmed
category: Prompt Results
promptName: "{prompt-name}"
promptVersion: "v1"
model:
runDate: YYYY-MM-DD
humanDecision: accepted | revised | rejected | reference-only
collectionPurpose: "{optional-mirror-of-my-note}"
my_note: "{why-save-this-prompt}"
sensitivity: internal
ingestStatus: queued
date ingested:
---

# {prompt-name} 실행 결과

## Prompt Request

대장이 프롬프트로 요청한 글 전체.

## Input Context

입력, 대상 파일, 참고 맥락.

## Work Progress

요청 처리 과정, 수정 대상, 실행한 명령과 검증, 생성 또는 변경된 파일, 남은 이슈.

## Output

모델 결과.

## Human Review

채택 여부, 수정 사항, 다음에 재사용할 이유.

## my_note

이 프롬프트를 저장하는 이유. 대장에게 한 번만 질문해서 받은 답변을 그대로 기록한다.

## Original Content

원본 요청과 작업 진행내용 전체.
```

`ingestStatus: queued`는 RAW 생성 직후의 초기 상태다. 저장 트리거의 기본 완료 절차가 성공하면 `ingestStatus: ingested`, `date ingested`를 반영한 뒤 원소스를 `ARCHIVE/`로 이동할 수 있다.

## 파일명 규칙

- 기본: `YYYY-MM-DD-HHMM-{project-slug}-{artifact-slug}.md`
- 프롬프트 결과: `YYYY-MM-DD-HHMM-{project-slug}-prompt-{prompt-slug}.md`
- 버전 갱신: `YYYY-MM-DD-HHMM-{project-slug}-{artifact-slug}-v2.md`
- `HHMM`은 24시간 형식이며, raw 파일을 생성한 로컬 시간을 사용한다.

## 저장과 이동의 차이

- 저장: 원본은 그대로 두고 raw 사본을 만든다. 기본적으로 이 사본은 WIKI 생성 후 `ARCHIVE/`로 이동한다.
- 이동: raw 사본을 만든 뒤 외부 원본을 제거하거나 위치를 바꿀 수 있다. 외부 원본 제거 전 대장 확인이 필수다.
- ingest 완료 이동: `WIKI/` md 생성 후 `RAW/` 원소스를 `ARCHIVE/`로 옮기는 완료 절차다.

## Ingest 후 Wiki 기본값

```yaml
explored: false
verificationStatus: unverified
confidence: medium
disputed: false
```
