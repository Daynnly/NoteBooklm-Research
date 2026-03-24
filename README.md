# NotebookLM 리서치 에이전트

> Claude Code + Google NotebookLM으로 구동되는 자동화 딥 리서치 에이전트

질문 하나로 Google NotebookLM의 Deep Research를 병렬로 실행하고, 수집된 소스를 품질 기준으로 자동 선별한 뒤, 출처가 인용된 고품질 답변을 Markdown 파일로 저장합니다.

---

## 주요 기능

- **병렬 Deep Research** — 3가지 관점(전략적/전문적/실무적)으로 동시에 검색 실행
- **소스 품질 자동 선별** — 1차성·검증가능성·구체성·최신성 4가지 기준으로 저품질 소스 제거
- **출처 인용 답변** — 남은 고품질 소스만 활용한 소스 인용 포함 최종 답변 생성
- **결과 자동 저장** — 답변을 `.md` 파일로 프로젝트 폴더에 자동 저장

---

## 워크플로우

```
/research <질문>
    │
    ├─ [Step 1] 질문 분석
    │
    ├─ [Step 2] 검색 주제 선정 (topic-selector)
    │           → 노트북 3개 동시 생성
    │           → 병렬 Deep Research 실행
    │           → 병렬 소스 임포트
    │
    ├─ [Step 3] 소스 품질 평가 (source-evaluator)
    │           → 1차성 / 검증가능성 / 구체성 / 최신성
    │
    ├─ [Step 4] 저품질 소스 자동 제거
    │
    └─ [Step 5] 최종 답변 생성 (answer-synthesizer)
                → cross_notebook_query로 3개 노트북 통합 질의
                → 결과 .md 파일 저장
```

---

## 사용 방법

### 사전 요구사항

- [Claude Code](https://claude.ai/code) 설치
- [notebooklm-mcp](https://github.com/svirins/notebooklm-mcp) 설치 및 Google 계정 인증

```bash
npm install -g notebooklm-mcp
nlm login
```

### 실행

```bash
# 프로젝트 디렉토리에서 Claude Code 실행
cd "NotebookLM 리서치 에이전트 폴더"
claude

# 슬래시 명령으로 리서치 시작
/research <질문>
```

**예시:**
```
/research 2025년 AI 코딩 도구 생산성 비교
/research 숏폼 영상 대본 작성 전략
/research 양자컴퓨팅 최신 연구 동향
```

---

## 프로젝트 구조

```
├── CLAUDE.md                          # 프로젝트 지시사항
├── .mcp.json                          # MCP 서버 설정
├── .claude/
│   ├── agents/
│   │   ├── topic-selector.md          # 검색 주제 선정 에이전트
│   │   ├── source-evaluator.md        # 소스 품질 평가 에이전트
│   │   └── answer-synthesizer.md      # 최종 답변 생성 에이전트
│   ├── skills/
│   │   └── research/
│   │       └── SKILL.md               # /research 스킬 (메인 오케스트레이터)
│   ├── rules/
│   │   └── workflow-rules.md          # 워크플로우 실행 규칙
│   └── settings.json                  # MCP 도구 권한 설정
└── *.md                               # 리서치 결과 파일들
```

---

## 에이전트 구성

| 에이전트 | 역할 |
|----------|------|
| `topic-selector` | 사용자 질문을 전략적/전문적/실무적 관점의 검색 쿼리 3개로 변환 |
| `source-evaluator` | 수집된 소스를 4가지 품질 기준으로 평가, 제거 대상 식별 |
| `answer-synthesizer` | 선별된 소스를 기반으로 출처 인용이 포함된 최종 답변 작성 |

---

## 소스 품질 평가 기준

| 기준 | 설명 |
|------|------|
| **1차성** | 원문/공식 발표/직접 데이터 여부 (블로그 요약·2차 가공 제외) |
| **검증가능성** | 발행기관·날짜·수치 근거 확인 가능 여부 |
| **구체성** | 정확한 수치·날짜·조건 명시 여부 |
| **최신성** | 2년 이내 최신 정보 여부 |

4가지 기준 중 2개 이상 "낮음"인 소스는 자동 제거됩니다.

---

## 리서치 결과 예시

- `AI_코딩도구_생산성_비교.md`
- `AI_에이전트_프레임워크_비교.md`
- `2025년_AI_에이전트_최신_트렌드.md`
- `숏폼_대본_작성법.md`
- `유튜브_콘텐츠_기획_핵심_전략.md`
- `클로드_코드_실전_활용법.md`
