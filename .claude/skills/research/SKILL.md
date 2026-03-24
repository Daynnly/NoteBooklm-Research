---
name: research
description: 질문을 입력하면 NotebookLM Deep Research로 고품질 소스를 수집하고, 품질 선별 후 최종 답변을 제공하는 리서치 에이전트
argument-hint: <질문>
user-invocable: true
allowed-tools: Agent, Write, mcp__notebooklm-mcp__notebook_get, mcp__notebooklm-mcp__notebook_query, mcp__notebooklm-mcp__research_start, mcp__notebooklm-mcp__research_status, mcp__notebooklm-mcp__research_import, mcp__notebooklm-mcp__source_delete, mcp__notebooklm-mcp__chat_configure, mcp__notebooklm-mcp__refresh_auth, mcp__notebooklm-mcp__batch, mcp__notebooklm-mcp__cross_notebook_query
---

사용자의 질문: **$ARGUMENTS**

아래 5단계 워크플로우를 순서대로 실행하세요.

---

## 오류 처리 규칙
- MCP 도구 호출 실패 시: 1회 재시도 후 실패하면 사용자에게 오류 보고
- 인증 오류(401/403): `refresh_auth()` 호출 후 원래 도구 재시도
- `research_status` timeout: 30초 대기 후 `research_status`를 1회 재호출 (task_id와 query 동일하게 유지)
- `notebook_query` 빈 결과: 검색 주제를 바꿔 추가 라운드 실행

---

## STEP 1: 질문 확인

사용자의 질문을 분석하고 다음을 확인합니다:
- 핵심 주제가 무엇인지
- 어떤 종류의 정보가 필요한지 (방법론, 사례, 개념 등)
- 한국어/영어 중 어떤 언어의 소스가 더 적합한지

사용자에게 다음을 안내합니다:
```
리서치를 시작합니다.
질문: $ARGUMENTS
```

---

## STEP 2: 검색 주제 선정 + 노트북 생성 + 병렬 Deep Research

### 2-1. 검색 주제 선정
`topic-selector` 서브에이전트를 호출합니다:
```
사용자 질문: $ARGUMENTS

이 질문에 대해 Google NotebookLM Deep Research에 입력할 최적의 검색 주제 3개를 선정해주세요.
전략적(넓은 맥락), 전문적(심층 기술/학술), 실무적(사례/방법) 관점을 각각 반영하세요.
```

에이전트가 반환한 **최종 3개 검색 쿼리**를 기록합니다.

사용자에게 선정된 검색 주제를 보여줍니다:
```
검색 주제 선정 완료:
1. [주제1]
2. [주제2]
3. [주제3]
병렬 Deep Research를 시작합니다 (최대 ~10분 소요)...
```

### 2-2. 노트북 3개 동시 생성
노트북 생성 전 `refresh_auth()`를 호출하여 인증 상태를 확인합니다.
- 성공이면 그대로 진행
- 실패이면 사용자에게 터미널에서 `! nlm login` 실행을 요청하고 완료 후 재시도

**단일 호출**로 3개 노트북을 동시에 생성합니다:
```
batch(action="create", titles="[주제1 제목], [주제2 제목], [주제3 제목]")
```
- 각 제목은 해당 주제를 15자 이내로 요약
- 응답에서 **3개 노트북의 ID를 각각 기록** (nb1_id, nb2_id, nb3_id)

### 2-3. 병렬 Deep Research 실행
**반드시 단일 메시지에서** 3개 `research_start`를 동시에 호출합니다:
```
research_start(query="[주제1]", mode="deep", notebook_id="nb1_id")
research_start(query="[주제2]", mode="deep", notebook_id="nb2_id")
research_start(query="[주제3]", mode="deep", notebook_id="nb3_id")
```
각 응답에서 **task_id를 기록** (t1, t2, t3)

3개 `research_status`를 동시에 반복 폴링합니다 (완료될 때까지 루프):
```
research_status(notebook_id="nb1_id", task_id="t1", query="[주제1]", max_wait=0)
research_status(notebook_id="nb2_id", task_id="t2", query="[주제2]", max_wait=0)
research_status(notebook_id="nb3_id", task_id="t3", query="[주제3]", max_wait=0)
```
- 첫 번째 폴링에서 task_id가 변경될 수 있음 — **응답의 task_id를 새로 기록**
- `status: "in_progress"`이면 계속 반복 폴링 (단일 메시지에서 3개 동시 호출 유지)
- `status: "completed"`인 노트북이 생기면 즉시 해당 노트북의 `research_import` 호출
- 아직 진행 중인 나머지 노트북은 계속 폴링
- 모든 노트북이 완료될 때까지 반복

**반드시 단일 메시지에서** 3개 `research_import`를 동시에 호출합니다:
```
research_import(notebook_id="nb1_id", task_id="[t1 최종]")
research_import(notebook_id="nb2_id", task_id="[t2 최종]")
research_import(notebook_id="nb3_id", task_id="[t3 최종]")
```

### 2-4. 소스 수량 확인
**단일 메시지에서** 3개 `notebook_get`을 동시에 호출하여 각 노트북의 소스 목록을 확인합니다.
- 각 소스의 `id`와 `title`을 노트북별로 기록 (STEP 3에서 source-evaluator에게 전달)
- **3개 노트북 소스 합계가 20개 미만**이면 추가 라운드 실행:
  - `topic-selector`를 재호출하여 **이전과 다른 새 주제** 요청
  - 추가 라운드에서는 `mode="fast"`로 기존 노트북 중 1개에 추가 연구 실행 (최대 2회 추가)
  - 3라운드 후에도 부족하면 현재 소스로 진행하고 사용자에게 안내

진행 상황 보고:
```
[완료] 병렬 Deep Research 완료
- 노트북1: [주제1] — [N]개 소스
- 노트북2: [주제2] — [N]개 소스
- 노트북3: [주제3] — [N]개 소스
- 총 소스: [합계]개
```

---

## STEP 3: 소스 품질 평가

> **이 단계는 반드시 실행해야 합니다. 소스 수가 많더라도 건너뛰지 마세요.**

`source-evaluator` 서브에이전트를 호출합니다:
```
NOTEBOOK_IDS:
- nb1_id=[노트북1 ID] (주제: [주제1], 소스 수: [N]개)
- nb2_id=[노트북2 ID] (주제: [주제2], 소스 수: [N]개)
- nb3_id=[노트북3 ID] (주제: [주제3], 소스 수: [N]개)

원래 질문: $ARGUMENTS

각 노트북에 대해:
1. notebook_get으로 소스 목록(id, title)을 수집한다
2. notebook_query로 품질이 낮은 제거 후보 소스를 식별한다 (4가지 기준: 1차성/검증가능성/구체성/최신성)
3. 제거 대상 소스의 source_id를 title→id 매핑으로 확인한다

최종 출력:
- 제거 대상 소스 목록 (소스명 + source_id + notebook_id)
- 노트북별 제거 source_ids 배열
```

source-evaluator 결과를 받으면 **평가 결과 전체를 사용자에게 출력**합니다.

---

## STEP 4: 저품질 소스 제거

> **이 단계는 STEP 3 완료 즉시 실행해야 합니다. 사용자 추가 확인 없이 진행합니다.**

source-evaluator가 제공한 제거 대상 목록을 확인합니다.

**제거할 소스가 있으면:**
1. 사용자에게 현황 보고:
   ```
   [소스 품질 선별 완료]
   제거 대상 [N]개 소스를 삭제합니다:
   - [소스명1] (노트북: [노트북명])
   - [소스명2] (노트북: [노트북명])
   ...
   ```
2. 노트북별로 각각 `source_delete(notebook_id=..., source_ids=[...], confirm=True)` 호출
   - 여러 노트북의 소스를 동시에 호출 가능 (단일 메시지에서 병렬 호출)
3. 제거 완료 보고:
   ```
   [완료] [N]개 소스 제거 완료
   - 노트북1: [남은 소스 수]개 남음
   - 노트북2: [남은 소스 수]개 남음
   - 노트북3: [남은 소스 수]개 남음
   - 전체 남은 소스: [M]개
   ```

**제거할 소스가 없으면:**
```
[완료] 모든 소스가 품질 기준을 통과했습니다.
전체 소스: [M]개 → 전량 최종 답변에 활용합니다.
```

---

## STEP 5: 최종 답변 생성

`answer-synthesizer` 서브에이전트를 호출합니다:
```
NOTEBOOK_IDS=[노트북1 ID],[노트북2 ID],[노트북3 ID]
사용자의 원래 질문: $ARGUMENTS

cross_notebook_query로 위 3개 노트북에 걸쳐 질문에 대한 상세 답변을 소스 인용과 함께 생성해주세요.
```

answer-synthesizer의 최종 답변을 사용자에게 전달합니다.

최종 답변을 MD 파일로 자동 저장합니다:
- 파일명: 질문의 핵심 키워드를 한국어로, 공백은 언더스코어로 (`예: 숏폼_대본_작성법.md`)
- 저장 위치: `C:\Users\promi\Claude Code\구글 노트북 LM 서치\`
- 내용: 최종 답변 전체 + 참고 소스 목록

---

## 완료 안내

```
리서치 완료!
- 노트북1: [주제1] (ID: [nb1_id])
- 노트북2: [주제2] (ID: [nb2_id])
- 노트북3: [주제3] (ID: [nb3_id])
- 최종 활용 소스: [M]개
- NotebookLM에서 추가 질문을 계속할 수 있습니다.
```
