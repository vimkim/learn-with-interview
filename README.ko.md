<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/hero-light.svg">
    <img src="./assets/readme/hero-light.svg" width="100%" alt="learn-with-interview: SQLite EMA 숙달도 게이트를 사용하는 Claude Code 소크라테스식 학습 플러그인">
  </picture>
</p>

<p align="center"><a href="./README.md">English</a> · <strong>한국어</strong></p>

`learn-with-interview`는 논문, 기사, 문서를 한 번에 한 문제씩 묻는 소크라테스식 학습 세션으로 바꾸는 Claude Code 플러그인입니다. 답변을 4개 루브릭 축으로 채점해 SQLite에 지수이동평균(EMA)을 누적하고, 숙달도 기준을 연속 2라운드 통과하거나 20라운드에 도달하거나 `stop`을 입력할 때까지 가장 약한 축을 파고듭니다.

## 동작 방식

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/how-it-works-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/how-it-works-light.svg">
    <img src="./assets/readme/how-it-works-light.svg" width="100%" alt="Claude Code SKILL.md와 bin/lwi SQLite CLI가 자료 읽기, 개념 추출, 표적 질문, EMA 채점, 조기 종료, 리포트 생성을 나누어 처리하는 워크플로 다이어그램">
  </picture>
</p>

Claude는 자료를 읽은 뒤(로컬 파일과 PDF는 `Read`, URL은 `WebFetch`) 핵심 개념 5~12개를 뽑고, 현재 EMA가 가장 낮은 축을 겨냥해 라운드마다 객관식 문제 하나를 냅니다. 답변이 들어오면 원문 구절을 인용해 피드백을 작성하고 채점 결과를 `bin/lwi`로 넘깁니다. Python 표준 라이브러리 CLI가 SQLite 저장, EMA 계산(`alpha = 0.4`), 연속 통과 횟수(`>= 0.80` 2연속) 판정, 최종 마크다운 리포트 생성을 맡습니다.

## 빠른 시작

필요 환경: Claude Code 2.1+, `PATH`에 잡힌 Python 3.6+(표준 라이브러리 `sqlite3`, `argparse`, `json`, `hashlib`만 사용).

```bash
# Try it for one session without registering a marketplace
claude --plugin-dir /path/to/learn-with-interview

# Or register locally via justfile (inspect recipes with: just --choose)
just install
```

설치한 뒤 Claude Code 안에서 아래 명령으로 세션을 시작합니다.

```text
/learn-with-interview:start ./papers/raft-consensus.pdf
```

마켓플레이스에서 설치하려면 `/plugin install learn-with-interview@<your-marketplace>`를 실행하세요. 마켓플레이스 구성 방법은 [Claude Code 플러그인 문서](https://code.claude.com/docs/en/plugins)를 참고하면 됩니다.

## 사용법과 루브릭

인자는 형태에 따라 자동으로 판별됩니다.

```text
/learn-with-interview:start ./path/to/material.md
/learn-with-interview:start https://example.com/article
/learn-with-interview:start ./paper.pdf
```

- `http://` 또는 `https://`: `WebFetch`로 가져옵니다.
- 그 외 경로: `Read`로 읽습니다(PDF는 `pages` 인자 사용).
- 빈 인자: 자료 경로를 한 번 묻습니다.
- 조기 종료: 어느 라운드에서든 `stop`, `quit`, `enough`를 입력하면 `USER_STOPPED` 상태로 종료하고 그때까지의 리포트를 남깁니다.
- 이어하기: 같은 자료를 다시 넘기면 소스 문자열과 로컬 파일 앞 64 KB의 SHA-256으로 기존 세션을 찾아 이어서 진행합니다. 새로 시작하려면 `lwi init --fresh "<source>"`를 실행하거나 `.learn-with-interview.db`를 지우세요.

### 루브릭 4개 축

매 라운드는 현재 EMA가 가장 낮은 축을 선택해 선택지 3개와 자유 서술 "Other" 항목을 제시합니다.

| 축 | 평가 기준 |
|---|---|
| Recall (회상) | 자료에 적힌 사실을 정확히 말했는가 |
| Reasoning (추론) | 사실 반복이 아니라 작동 이유와 원리를 설명했는가 |
| Application (응용) | 자료에 없는 새 상황에 개념을 적용할 수 있는가 |
| Synthesis (종합) | 다른 개념과 연결하거나 한계와 반례를 짚는가 |

점수 기준은 `1.0`(정확), `0.7`(대체로 정확, 작은 누락), `0.4`(부분 정답, 큰 누락), `0.0`(오답 또는 빈 답)입니다. 이번 문제가 평가하지 않은 축은 `-1`로 기록해 기존 EMA를 유지합니다.

### 숙달도 게이트와 종료 조건

각 축의 첫 점수는 그대로 초기 EMA가 되고, 이후에는 `ALPHA = 0.4`로 갱신합니다.

```text
ema_new = (1 - alpha) * ema_prev + alpha * this_round_score
```

아래 조건 중 하나라도 먼저 만족하면 세션을 마칩니다.

1. 4개 축의 EMA가 모두 `>= 0.80`인 상태가 2라운드 연속 이어짐 (`MASTERY_GATE_MET`).
2. 진행 라운드가 20회에 도달 (`MAX_ROUNDS`).
3. 사용자가 `stop`, `quit`, `enough`를 입력 (`USER_STOPPED`).

### 작업 디렉터리에 생성되는 파일

| 파일 | 담당 | 용도 |
|---|---|---|
| `.learn-with-interview.db` | `lwi` | 세션, 개념, 라운드 기록을 담는 SQLite DB |
| `.learn-with-interview-report-<slug>.md` | `lwi` | 최종 숙달도 표와 전체 문답 기록 |

### CLI 레퍼런스

플러그인이 활성화된 동안 `bin/lwi`가 `PATH`에 추가됩니다. 모든 명령은 stdout으로 JSON을 출력하고, 상태를 바꾸는 명령은 stdin에서 JSON을 읽습니다.

```text
lwi init <source> [--fresh]            # Create or resume a session
lwi set-concepts --session N           # Store extracted concepts (JSON on stdin)
lwi next-target  --session N           # Return weakest dim and up to 3 candidates
lwi score        --session N           # Record one round (JSON on stdin)
lwi status       --session N           # Return current session state
lwi stop         --session N           # Mark session USER_STOPPED
lwi report       --session N           # Write final markdown report file
```

`score` 호출 예시(`-1`은 미측정 축):

```bash
echo '{"concept":1,"dim":"recall","question":"What is X?","answer":"...",
       "critique":"...","recall":0.8,"reasoning":-1,"application":-1,"synthesis":-1}' \
  | lwi score --session 1
```

게이트 기준은 `bin/lwi` 상단 상수를 바꿔 조정할 수 있습니다.

```python
ALPHA = 0.4           # EMA smoothing factor
GATE = 0.80           # Required EMA per dimension
STREAK_NEEDED = 2     # Consecutive rounds at gate to terminate
MAX_ROUNDS = 20       # Hard cap
```

## 설계 노트

### 왜 상태를 CLI로 분리했나?

상태 관리를 모델 출력에 맡기면 매 라운드 불어나는 JSON을 다시 쓰고, EMA를 직접 계산하고, 루브릭 표와 긴 최종 리포트를 매번 새로 생성해야 합니다. 10라운드 세션 기준으로 기록 작업에만 출력 토큰 약 5,000개가 듭니다. 저장, 계산, 표 포매팅을 `bin/lwi`로 넘기면 이를 약 1,500토큰 수준(약 70% 감소)으로 줄이고 `skills/start/SKILL.md` 길이도 약 45% 짧아집니다.

- Claude는 전체 상태 JSON 대신 8줄짜리 `score` 페이로드만 보냅니다.
- `bin/lwi`가 만든 `display` 표를 Claude가 그대로 전달합니다.
- `lwi report`가 SQLite를 한 번 읽어 마크다운 리포트를 작성합니다.

### 왜 SQLite인가?

- 라운드 단위 원자적 커밋으로 중단 시 파일 손상을 막습니다.
- `source_hash` 조회로 이어하기 판정이 빠릅니다.
- Python 표준 라이브러리만으로 동작해 추가 설치가 없습니다.

### 프로젝트 구조

```text
learn-with-interview/
├── .claude-plugin/
│   ├── marketplace.json    # Local marketplace manifest
│   └── plugin.json         # Plugin metadata (name, version, author)
├── bin/
│   └── lwi                 # Python 3 stdlib CLI (SQLite + EMA)
├── skills/
│   └── start/
│       └── SKILL.md        # Socratic interview protocol
├── justfile                # Local install, update, status, validate recipes
└── README.md
```

## 개발과 라이선스

자주 쓰는 `justfile` 레시피(`just --choose`로 대화형 선택 가능):

- `just install`: 현재 저장소를 사용자 범위 마켓플레이스(`learn-with-interview-local`)로 등록하고 플러그인을 설치합니다.
- `just update`: `SKILL.md`나 `bin/lwi`를 고친 뒤 로컬 마켓플레이스를 갱신합니다.
- `just status`: 등록된 마켓플레이스와 설치된 플러그인을 출력합니다.
- `just validate`: 저장소에 대해 `claude plugin validate`를 실행합니다.
- `just uninstall`: 플러그인과 로컬 마켓플레이스 등록을 제거합니다.

라이선스: `.claude-plugin/plugin.json`에 `"license": "MIT"`가 선언되어 있으며, 저장소 루트에는 별도의 `LICENSE` 파일이 없습니다.
