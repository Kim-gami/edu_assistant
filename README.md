# 🎓 EduAssistant — 강의 자동 전사 및 퀴즈 생성 서비스

> 브라우저에서 재생 중인 강의 오디오를 실시간으로 받아 전사하고,
> 로컬 LLM이 섹션별 객관식 퀴즈와 해설을 만들어 주는 1인 개발 서비스

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

---

## 📌 문제 정의
- 강의를 들으며 핵심을 정리하고 복습 문제를 만드는 데 시간이 많이 들어 집중이 흐트러짐
- 강의 내용으로 문제를 자동 생성하면 복습 효율을 높일 수 있다고 판단

## 🏗 아키텍처

```
브라우저 (Chrome/Edge)
  getDisplayMedia → Int16 PCM → WebSocket /ws/audio
        ↓
FastAPI
  16kHz mono 30초 WAV 청크로 버퍼링
        ↓
STT: faster-whisper large-v3 (VAD, 한국어 고정)
        ↓
PostgreSQL (비동기 SQLAlchemy + asyncpg, Alembic)
        ↓
퀴즈 생성: Qwen2.5-7B-Instruct via Ollama
  (OpenAI 호환 API, JSON 출력)
        ↓
Jinja2 + HTMX 웹 UI
```

Docker Compose로 `db`(PostgreSQL) · `ollama` · `app`(FastAPI) 세 서비스를 함께 띄웁니다.

## 🧭 설계 결정 (docs/decisions)
| 결정 | 선택 | 이유 |
|------|------|------|
| ADR-001 STT | faster-whisper | 세그먼트 단위 텍스트만 필요해 whisperx의 단어 정렬이 불필요, CTranslate2 기반으로 빠르고 VRAM이 적음, VAD 내장 |
| ADR-002 LLM | Qwen2.5-7B-Instruct (Ollama) | 8GB VRAM에서 실행, 한국어 양호, OpenAI 호환 API라 `base_url`만 바꾸면 클라우드 LLM으로 교체 가능 |
| 오디오 입력 | 브라우저 캡처 + WebSocket | 초기 Windows WASAPI 방식은 Linux 컨테이너에서 실행 불가 → 풀 컨테이너화를 위해 전환 |

## 🔍 주요 구현
**1. 실시간 오디오 스트리밍**
- 브라우저 `getDisplayMedia`로 시스템 오디오 캡처, Float32 → Int16 변환 후 WebSocket 이진 전송
- 서버에서 30초 WAV 청크로 버퍼링해 청크 단위로 전사 결과 누적

**2. 비동기 작업 파이프라인**
- Job 상태(pending → processing → done / failed)를 DB로 관리하고 청크별 STT 결과를 누적
- 비동기 SQLAlchemy 세션과 Alembic 마이그레이션으로 스키마 버전 관리

**3. LLM 퀴즈 생성**
- 전사 텍스트를 문장 경계 기준 N개 섹션으로 나눠 섹션마다 1문제씩 출제하도록 프롬프트 설계
- 오답 선택지는 "강의를 잘못 이해하면 고를 법한" 것으로, 해설은 정답 근거 + 오답별 이유로 규칙화
- `response_format=json_object`, temperature 0.3으로 JSON 출력 일관성 확보

**4. 테스트**
- pytest로 STT · 전처리 · 퀴즈 생성 단위 테스트

## 🗺 다음 단계
- 임베딩 기반으로 인트로·잡담 구간을 걸러내는 전처리 (`preprocessor.py`, 구현 예정)
- STT 벤치마크(WER · RTF · VRAM) 스크립트 완성 (`scripts/benchmark_stt.py`)
- AWS EC2 배포 후 Kubernetes 전환

## 🚀 실행 방법
```bash
git clone https://github.com/Kim-gami/edu_assistant
cd edu_assistant
cp .env.example .env
ollama pull qwen2.5:7b-instruct   # 최초 1회
docker-compose up
```

## 👤 개발
- 1인 개발 (2026.05 ~ 2026.06), Claude Code를 활용해 설계 문서(CLAUDE.md, ADR)와 함께 개발
