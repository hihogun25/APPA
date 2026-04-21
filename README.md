# APPA — Audio Production Pipeline Agent

> SBS 기술인협회 TPC(Tech Project Challenge) 2026  
> 팀: 황돈희(팀장) · 신지엽(에이전트 설계) · 주호건(실무/QC)

---

## 프로젝트 개요

방송 제작 오디오를 AI 에이전트가 분석하고, 문제 구간 탐지부터 normalizing까지 지원하는 실험형 오디오 제작 자동화 시스템.

- **편집툴**: Pro Tools (우선), Premiere Pro (추후 확장)
- **에이전트 방식**: Human-in-the-loop (에이전트가 제안 → 사람이 승인)
- **인터페이스**: MCP(Model Context Protocol) 기반 Claude 에이전트 연동

---

## 기술 스택 선택 근거

| 항목 | 선택 | 이유 |
|------|------|------|
| 언어 | **Python** | 오디오 처리 생태계 최강(librosa, pyloudnorm), MCP SDK 공식 지원, Pro Tools RPC 연동 래퍼(py-ptsl) 존재 |
| Pro Tools 연동 | **Pro Tools Scripting SDK (gRPC/RPC)** | Avid 공식 제공, Windows 지원, localhost:31416 포트로 세션 제어 가능. Python 래퍼: py-ptsl |
| 세션 파싱 | **ptformat** | .ptx 파일 오픈소스 파서. RPC 연결 없이 세션 구조 읽기 가능 |
| 음량 분석 | **pyloudnorm** | ITU-R BS.1770-4/5 구현, EBU R128 기준 LUFS·LRA·True Peak 측정 |
| 오디오 I/O | **soundfile** | WAV/AIFF 방송 포맷 네이티브 지원, librosa 백엔드로도 활용 |
| 스펙트럼 분석 | **librosa** | 클리핑 탐지, 노이즈 플로어 분석, 파형 시각화 |
| MCP 서버 | **FastMCP (mcp 패키지)** | Anthropic 공식 Python SDK, Claude와 직접 연동 |

---

## 시스템 아키텍처

```
┌─────────────────────────────────────────────────────────┐
│                     Claude (에이전트)                    │
│         "이 파일 분석해줘" / "클리핑 구간 고쳐줘"         │
└─────────────────────┬───────────────────────────────────┘
                      │ MCP Protocol
┌─────────────────────▼───────────────────────────────────┐
│                   APPA MCP Server                        │
│              (mcp_server/server.py)                      │
│                                                          │
│  Tools:                    Resources:                    │
│  • analyze_audio()         • /session/current            │
│  • detect_problems()       • /session/tracks             │
│  • apply_normalize()       • /reports/{id}               │
│  • get_session_info()                                    │
│  • export_region()         Prompts:                      │
│                            • broadcast_qc_workflow       │
│                            • roughcut_check              │
└────────┬──────────────────────────┬─────────────────────┘
         │                          │
┌────────▼────────┐      ┌──────────▼──────────┐
│  Audio Engine   │      │  Pro Tools Bridge    │
│                 │      │                      │
│ • Loudness분석  │      │ • RPC via py-ptsl    │
│   (pyloudnorm)  │      │   (localhost:31416)  │
│ • Clipping탐지  │      │ • .ptx 파일 파싱     │
│   (librosa)     │      │   (ptformat)         │
│ • True Peak측정 │      │ • 트랙/클립 정보     │
│ • 노이즈 분석   │      │ • 구간 Export 요청   │
│ • 보고서 생성   │      │ • 타임라인 이동      │
└─────────────────┘      └──────────────────────┘
```

---

## 디렉토리 구조

```
APPA/
├── README.md                    ← 이 파일
├── requirements.txt             ← Python 의존성
├── config/
│   └── broadcast_standards.yaml ← 방송 규격 기준값 (EBU R128, KBS/MBC/SBS)
│
├── mcp_server/                  ← Claude와 통신하는 MCP 서버
│   ├── server.py                ← FastMCP 서버 진입점
│   └── tools/
│       ├── audio_tools.py       ← analyze, detect, normalize MCP 툴
│       ├── session_tools.py     ← Pro Tools 세션 관련 MCP 툴
│       └── prompts.py           ← QC 워크플로우 프롬프트 템플릿
│
├── audio_engine/                ← 핵심 오디오 처리 모듈
│   ├── analyzer.py              ← 음량(LUFS/LRA), True Peak 측정
│   ├── detector.py              ← 클리핑, 노이즈, 음량 편차 탐지
│   ├── normalizer.py            ← 방송 규격 기준 normalizing
│   └── reporter.py              ← 분석 결과 → 보고서(JSON/HTML)
│
├── protools_bridge/             ← Pro Tools 연동 레이어
│   ├── rpc_client.py            ← py-ptsl 래퍼 (Scripting SDK RPC)
│   ├── session_parser.py        ← ptformat 기반 .ptx 파일 파싱
│   └── controller.py           ← 세션 열기/닫기, 구간 Export 제어
│
├── agent/                       ← 에이전트 워크플로우
│   ├── workflow.py              ← Human-in-the-loop 승인 흐름 정의
│   └── scenarios.py            ← 3개 MVP 시나리오 구현
│
└── tests/
    ├── sample_audio/            ← 테스트용 오디오 샘플
    └── test_analyzer.py
```

---

## MVP 3개 시나리오

### 시나리오 1: 기제작물 보정 (Post-Production QC)
```
오디오 파일 입력
→ LUFS / True Peak / 클리핑 / 노이즈 전체 분석
→ 문제 구간 리포트 생성
→ 사람 승인 후 자동 normalizing 적용
→ 보정본 출력
```

### 시나리오 2: 종편 전 최종 점검 (Pre-TX Check)
```
Pro Tools 세션 연결
→ 트랙별 음량 편차 점검
→ 방송 규격 위반 구간 마킹
→ 담당자에게 경고 리포트 전달
```

### 시나리오 3: 러프컷/파인컷 중간 점검 (Edit Stage Check)
```
편집 중인 세션 파일 (.ptx) 파싱
→ 클립 단위 음량 편차 탐지
→ 균형 깨진 구간 리스트업
→ 수정 우선순위 제안
```

---

## 방송 규격 기준 (config/broadcast_standards.yaml 에 정의)

| 항목 | 기준값 | 규격 |
|------|--------|------|
| Integrated Loudness | -24 LUFS ± 2 | EBU R128 / KBS·SBS 기준 |
| True Peak | -1 dBTP 이하 | ITU-R BS.1770-5 |
| Loudness Range (LRA) | 20 LU 이하 | EBU R128 |
| 클리핑 판정 | 0 dBFS 도달 연속 3 샘플 이상 | 내부 기준 |
| 노이즈 플로어 | -60 dBFS 초과 시 경고 | 내부 기준 |

---

## 개발 순서 (Phase)

### Phase 1 — 오디오 분석 엔진 (독립 실행)
- [ ] `audio_engine/analyzer.py` — LUFS, True Peak 측정
- [ ] `audio_engine/detector.py` — 클리핑, 노이즈 탐지
- [ ] `audio_engine/reporter.py` — JSON 보고서 출력
- [ ] 테스트: WAV 파일 넣고 분석 결과 확인

### Phase 2 — MCP 서버 구축
- [ ] `mcp_server/server.py` — FastMCP 서버 세팅
- [ ] `mcp_server/tools/audio_tools.py` — 분석 툴 MCP 등록
- [ ] Claude Desktop에서 MCP 서버 연결 테스트

### Phase 3 — Pro Tools 연동
- [ ] Avid Developer 계정 등록 및 Scripting SDK 다운로드
- [ ] py-ptsl 설치 및 RPC 연결 테스트
- [ ] `protools_bridge/rpc_client.py` — 세션 정보 읽기
- [ ] `protools_bridge/controller.py` — 구간 Export 자동화

### Phase 4 — 에이전트 워크플로우
- [ ] Human-in-the-loop 승인 흐름 구현
- [ ] 3개 시나리오 end-to-end 테스트
- [ ] 실제 기제작물로 파일럿 검증

---

## 설치 및 실행

```bash
# 의존성 설치
pip install -r requirements.txt

# MCP 서버 실행
python mcp_server/server.py

# 단독 오디오 분석 (테스트용)
python audio_engine/analyzer.py --input sample.wav
```

---

## 주요 참고 자료

- [Avid Pro Tools Scripting SDK](https://developer.avid.com/scripting/)
- [py-ptsl — Python Pro Tools RPC 래퍼](https://github.com/iluvcapra/py-ptsl)
- [ptformat — .ptx 파일 파서](https://github.com/zamaudio/ptformat)
- [MCP Python SDK (Anthropic 공식)](https://github.com/modelcontextprotocol/python-sdk)
- [pyloudnorm — EBU R128 음량 측정](https://github.com/csteinmetz1/pyloudnorm)
- [ITU-R BS.1770-5](https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/en)
- [EBU R128 방송 음량 규격](https://tech.ebu.ch/loudness)
