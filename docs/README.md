# 문서 인덱스

이 저장소 루트에 있는 **주요 디렉터리**를 한눈에 이해할 수 있도록, 아래에 **친절한 안내서**를 모아 두었습니다. 처음이셔도 순서대로 읽으면 큰 그림이 잡힙니다.

| 문서 | 대상 | 한 줄 설명 |
|------|------|------------|
| [eval.md](./eval.md) | `eval/` | 모델 품질을 **벤치마크**로 측정하는 스크립트 모음 |
| [exaone.md](./exaone.md) | `exaone/` | **라이브러리** — LLM, 에이전트, RAG, 메모리, 관측 |
| [k_exaone_2.md](./k_exaone_2.md) | API · eval | **K-EXAONE 2.0** — `enable_thinking` · **`preserve_thinking`** (agentic vs chitchat) |
| [infrastructure.md](./infrastructure.md) | `infrastructure/` | **Postgres·임베딩** 등 인프라와 RAG/그래프 빌드 |
| [recipes.md](./recipes.md) | `recipes/` | **Track 00–10 노트북** — bootstrap부터 캡스톤·eval까지 |
| [implementations.md](./implementations.md) | `implementations/` · `submodules/` (직접 clone) | **Proof Gallery** — 선진 OSS 하니스 + EXAONE (고수용) |
| [test.md](./test.md) | `test/` | **단위 테스트** — 패키지·인프라·참조 구현 검증 |

운영·SLO·보안 요약은 루트의 **[`PLAYBOOK.md`](../PLAYBOOK.md)** 를 함께 보시면 좋습니다.

## 커뮤니티 연동 가이드

[EXAONE 설치·연동 가이드](https://ykoh42.github.io/exaone-integrations/)는 커뮤니티가 관리하는 자료입니다. 호스팅된 K-EXAONE을 OpenCode에 연결하거나 LangChain·Strands에서 도구 호출 예제를 실행하는 방법을 한국어와 영어로 안내합니다.
