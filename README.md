<p align="center">
  <img src="docs/assets/retrieval-mark.svg" alt="TREC2026 RAG 저장소 로고" width="96" height="96">
</p>
<h1 align="center">TREC2026 RAG</h1>
<p align="center"><strong>검색에서 검증 가능한 runfile까지.</strong><br>ClimbMix · Pyserini REST · Python 표준 라이브러리</p>
<p align="center">
  <a href="#quick-start">빠른 시작</a> ·
  <a href="#scope">구현 범위</a> ·
  <a href="#commands">명령어</a> ·
  <a href="#docs">문서</a> ·
  <a href="https://trec-rag.github.io/">공식 트랙</a>
</p>

TREC RAG 2026을 위한 **retrieval baseline과 RAG 실험 작업공간**입니다. Topic의 `title`로 Pyserini REST API를 검색하고, 응답을 캐시한 뒤 표준 TREC runfile을 생성·검증합니다. 현재 실행 가능한 범위는 retrieval이며, 답변 생성과 reranking은 후속 실험을 위한 설정·디렉터리만 준비되어 있습니다.

이 저장소는 개인 구현이며 TREC 공식 배포물이 아닙니다. 저장된 규칙 자료는 2026-05-31 기준 스냅샷입니다. 공식 사이트에는 이후 공개된 2026 test topics와 baseline 안내가 있으므로 최신 입력·제출 규칙은 [공식 트랙 페이지](https://trec-rag.github.io/)를 기준으로 확인하세요.

<a id="scope"></a>
## 구현 범위

| 단계 | 현재 제공하는 기능 |
| --- | --- |
| 입력 | Topic JSONL의 `id`, `title`, `narrative` 파싱·필수 필드 확인 |
| 검색 | `climbmix-400b` 검색, 단일 문서 조회, 인증된 health check |
| 기록 | Topic별 원본 검색 응답 캐시와 6열 TREC runfile 출력 |
| 검증 | Topic coverage, rank·score 순서와 row 형식 검사 |
| 다음 단계 | Reranking, evidence selection, citation 기반 생성, RAG JSONL 검증 |

`topics → title 검색 → 응답 캐시 → TREC runfile → 로컬 검증`

<a id="quick-start"></a>
## 빠른 시작

**Python 3.10 이상**이 필요합니다. 별도 Python 패키지는 설치하지 않습니다. 아래 명령은 저장소 루트에서 실행하며, Windows와 macOS·Linux에서 같은 CLI를 사용합니다 (`python` 대신 `python3`가 필요한 환경은 해당 이름으로 실행).

### 1. CLI 확인 — 네트워크·토큰 불필요

```bash
git clone https://github.com/orqan137/TREC2026_RAG.git
cd TREC2026_RAG
python scripts/trec_search.py --help
```

필요하면 `python -m venv .venv`로 별도 가상환경을 만들 수 있습니다.

### 2. API 설정

[`.env.example`](.env.example)을 `.env.local`로 복사한 뒤, 발급받은 토큰과 사용할 API 주소를 로컬에서 설정합니다.

| 변수 | 용도 |
| --- | --- |
| `PYSERINI_API_TOKEN` | API 인증 토큰 (`PYSERINI_TOKEN`도 지원) |
| `PYSERINI_API_BASE_URL` | 사용할 Pyserini REST endpoint |

API 주소와 접근 권한은 서비스 운영자의 현재 안내로 확인하세요. 저장소에 기록된 기본 주소의 가용성은 보장하지 않습니다. 환경변수는 dotenv 값보다 우선하며, `--base-url`로 요청 주소를 명시할 수도 있습니다. 토큰은 명령 인자나 커밋에 넣지 않습니다.

### 3. 샘플 검색과 검증

`health`와 `run`은 인증된 외부 API를 호출합니다. `validate-run`은 이미 생성한 파일을 로컬에서 검사합니다.

```bash
python scripts/trec_search.py health
python scripts/trec_search.py run --topics data/topics/sample_trec_rag_2026_queries.jsonl --out outputs/runs/sample.tsv --hits 3 --run-id smoke-test
python scripts/trec_search.py validate-run --topics data/topics/sample_trec_rag_2026_queries.jsonl --runfile outputs/runs/sample.tsv
```

샘플 topic은 실행 확인용입니다. 공식 평가 데이터나 성능 측정 결과를 대신하지 않습니다.

### 4. 공식 topic으로 실행

사용 권한이 있는 공식 topic 파일을 `data/topics/trec_rag_2026_queries.jsonl`에 배치합니다. 기본 경로와 검색 깊이는 [`configs/search_pipeline.json`](configs/search_pipeline.json)에 있습니다.

```bash
python scripts/trec_search.py run --config configs/search_pipeline.json
python scripts/trec_search.py validate-run --config configs/search_pipeline.json
```

기본 출력은 `outputs/runs/r_output_trec_rag_2026.tsv`, 캐시는 `data/cache/pyserini/`입니다. Runfile은 `topic_id Q0 docid rank score run_id` 형식입니다. 로컬 형식 검사 통과가 공식 제출 승인이나 검색 품질을 보장하지는 않습니다.

<a id="commands"></a>
## 명령어

| 명령 | 용도 | API 필요 |
| --- | --- | --- |
| `health` | Root endpoint와 인증된 검색 확인 | 예 |
| `search "query" --hits 5` | 단일 query 검색 | 예 |
| `fetch-doc DOCID` | 문서 payload 조회 | 예 |
| `run` | Topic 파일에서 retrieval runfile 생성 | 예 |
| `validate-run` | 기존 runfile 검증 | 아니요 |

각 명령 뒤에 `--help`를 붙이면 전체 옵션을 볼 수 있습니다. 단일 검색·문서 조회 결과는 기본적으로 `tmp/`에 저장됩니다.

<a id="docs"></a>
## 코드와 문서

| 경로 | 읽을 내용 |
| --- | --- |
| [`src/trec2026/search_pipeline.py`](src/trec2026/search_pipeline.py) | API client, topic parser, retrieval 실행과 runfile validator |
| [`scripts/trec_search.py`](scripts/trec_search.py) | CLI 진입점 |
| [`docs/project_structure.md`](docs/project_structure.md) | 폴더별 책임과 산출물 위치 |
| [`docs/trec2025_experiment_analysis.md`](docs/trec2025_experiment_analysis.md) | 과년도 실험 분석과 후속 설계 근거 |
| [`experiments/`](experiments/README.md) · [`configs/`](configs/README.md) | Retrieval·reranking·generation 실험 영역과 설정 |
| [`data/`](data/README.md) · [`outputs/`](outputs/README.md) | 입력·캐시·평가 산출물의 보관 정책 |
| [`초기 기준 기록`](docs/reference-snapshot-2026-05-31.md) | 기존 README의 규칙·설계·초기 검증 기록 보존본 |
| [`trec_rag_skills/skills/`](trec_rag_skills/skills/) | 로컬에 보존한 트랙/API 참고 자료 |

## 재현 범위와 공개 정책

이 저장소에는 sample topics와 구현 코드가 포함되어 있습니다. 실제 검색에는 외부 API의 토큰·네트워크 접근이 필요하며, 공식 topic·corpus·qrels와 기존 실행 산출물은 포함하지 않습니다. 초기 API smoke 결과는 과거 기록으로 보존했으며, 현재 성능 점수나 API 정상 동작을 주장하지 않습니다.

`.env*`(예제 제외), 인증 헤더, 캐시, 검색 결과와 빌드 환경은 [`.gitignore`](.gitignore)로 제외합니다. 생성한 결과를 공유하기 전에는 데이터 사용 조건과 토큰·개인정보 포함 여부를 확인하세요.

자체 코드의 재사용 라이선스는 아직 명시되어 있지 않습니다. 외부 데이터와 참고 자료에는 각 원문의 이용 조건이 적용됩니다.
