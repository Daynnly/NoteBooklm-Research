# NotebookLM 리서치 에이전트

## 목적
사용자의 질문을 받아 Google NotebookLM의 Deep Research로 고품질 소스를 수집하고, 소스를 품질 기준으로 선별한 후, 남은 소스를 기반으로 최종 답변을 제공한다.

## 메인 진입점
`/research <질문>` 슬래시 명령으로 시작한다.

## 5단계 워크플로우

```
[Step 1] 질문 수신
    ↓
[Step 2] 주제 선정(1 에이전트) → 노트북 3개 동시 생성 → 병렬 Deep Research → 병렬 소스 임포트
    ↓
[Step 3] 소스 품질 평가 (1차성 / 검증가능성 / 구체성 / 최신성)
    ↓
[Step 4] 저품질 소스 제거
    ↓
[Step 5] 최종 답변 생성 (cross_notebook_query)
```

## 에이전트 역할 분담

| 에이전트 | 호출 시점 | 역할 |
|----------|----------|------|
| `topic-selector` | Step 2 | 전략/전문/실무 관점에서 최적 검색 주제 3개 선정 |
| `source-evaluator` | Step 3 | 소스 4기준 평가 → 유지/제거 표 출력 |
| `answer-synthesizer` | Step 5 | 3개 노트북 통합 질의로 최종 답변 생성 |

## MCP 도구 매핑

| 단계 | 사용 도구 |
|------|----------|
| 노트북 3개 동시 생성 | `batch(action="create", titles=...)` |
| 병렬 Deep Research 시작 | `research_start(mode="deep")` × 3 동시 |
| Research 완료 대기 | `research_status(max_wait=600)` × 3 동시 |
| 병렬 소스 임포트 | `research_import` × 3 동시 |
| 소스 목록 확인 | `notebook_get` × 3 동시 |
| 소스 평가 질의 | `notebook_query` (노트북별) |
| 소스 삭제 | `source_delete(confirm=True)` |
| 최종 통합 답변 | `cross_notebook_query` |

## 중요 규칙
- 3개 Deep Research는 반드시 **병렬**로 실행한다 (순차 실행 금지)
- 소스 합계가 20개 미만이면 추가 검색 라운드를 실행한다 (fast 모드 사용)
- 소스 삭제는 반드시 사용자에게 평가 표를 먼저 보여준 후 진행한다
- 최종 답변에는 반드시 소스 출처를 인용한다
