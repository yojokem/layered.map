# MoneyPrinterTurbo 로컬 설치·설정 가이드 (레이어드용)

> 원칙은 `CLAUDE.md`, 현재 상태는 `PROGRESS.md` 참고. 이 문서는 MoneyPrinterTurbo(이하 MPT) 설치·설정 절차와, 레이어드 원칙에 비춰 주의할 지점만 담는다.
> 출처: https://github.com/harry0703/MoneyPrinterTurbo (2026-08-19 기준 코드 확인)

## 0. 왜 로컬(Claude Code) 세션인가

이 가이드는 **클라우드 세션이 아니라 로컬 Claude Code 세션 기준**이다. 이유:
- MPT는 Pexels/Pixabay/Coverr 소재 API, 각종 TTS/LLM API를 직접 호출한다. `PROGRESS.md`의 환경 제약 표에 따르면 `api.unsplash.com`/`api.pexels.com`은 클라우드 세션에서 차단되고 로컬 세션에서만 정상 접근된다.
- 첫 실행 시 `ffmpeg`, (whisper 자막 사용 시) `faster-whisper` 모델(수 GB)을 로컬 디스크에 받는다.
- GitHub push와 마찬가지로, API 키 발급·계정 인증은 프로스트 본인만 가능(CLAUDE.md 원칙 6) — 이 가이드는 설치·설정 절차만 정리하고, 실제 키 발급/입력은 본인 몫이다.

## 1. 설치 (macOS/Linux, uv 방식 권장)

```shell
git clone https://github.com/harry0703/MoneyPrinterTurbo.git
cd MoneyPrinterTurbo
uv python install 3.11
uv sync --frozen
```

`uv`가 없다면 `venv + pip`로도 가능:

```shell
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Docker로 격리 실행하고 싶으면:

```shell
docker compose -f docker-compose.release.yml up
```
(사전에 `config.example.toml`을 `config.toml`로 복사해둬야 컨테이너가 마운트해서 씀)

## 2. 설정 (`config.toml`)

최초 실행 시 `config.example.toml`을 복사해 `config.toml`이 자동 생성된다. WebUI 기본 설정에서 아래를 채운다 (전부 프로스트 본인이 발급한 키를 직접 입력):

| 항목 | 레이어드 맥락 |
| --- | --- |
| LLM Provider | 대본 자동 생성용. Kimi/OpenAI/Gemini/DeepSeek 등 중 택1 — Claude가 이미 대본을 쓰고 있으므로, MPT의 LLM 대본 생성 기능은 **끄고 커스텀 스크립트만 입력하는 용도**로 쓰는 걸 권장 (아래 3번 참고) |
| 소재 소스 | **Pexels / Pixabay / Coverr — 전부 무료 스톡 공식 API**, CLAUDE.md 원칙 2(공식 API만, 민간 플랫폼 스크래핑 금지)와 합치. API 키는 각 서비스에서 무료 발급 |
| TTS | 기본 **Edge TTS(무료, 키 불필요)**. 원칙 4(저자본)에 부합. 유료 TTS(ElevenLabs 등)는 원칙 4에 따라 기본 도입 안 함 |
| 자막(subtitle_provider) | `edge`(TTS 타임스탬프, 빠름, 기본) 또는 `whisper`(로컬 전사, GPU 권장) — 레이어드는 소량 제작이라 `edge`로 충분 |
| 자막 폰트/배경음악 | `resource/fonts`, `resource/songs`에 파일 추가 — **레이어드 타이포(Wanted Sans/Pretendard, 원칙 8)로 교체 필요**, MPT 기본 폰트 그대로 쓰면 원칙 위반 |

## 3. 실행 방식 — 소재 방문 여부로 자동화 범위를 가른다 (2026-08-20 결정)

레이어드 콘텐츠는 두 갈래로 나뉘고(CLAUDE.md 콘텐츠 구조), MPT 활용 범위도 이를 따라간다.

### 3-1. "정직한 계획 편"(방문 미확인 — 오사카·신촌 등) → MPT **풀 자동 생성**

스톡 영상 기반이라 원칙 2의 "직접 촬영본 우선"이 애초에 적용되지 않는 소재다. 대본은 Claude가 작성하되(원칙 9: 계획형 서술, 완료형 서사 금지), 소재 매칭·자막·합성까지 MPT에 맡겨도 원칙과 충돌하지 않는다.

- WebUI/CLI에 **커스텀 스크립트**로 Claude가 쓴 대본을 그대로 입력(MPT의 LLM 자동 대본 생성 기능은 끔 — 대본은 이미 Claude 담당)
- 소재 소스는 Pexels/Pixabay/Coverr(공식 API, 원칙 2 충족)
- 합성 결과물을 "완성 영상"으로 바로 씀 — 이 경우 한정으로 원칙 1("영상 편집만 예외")의 예외로 취급. 단, **완료형처럼 보이는 소재 컷(예: 실제로 걷는 듯한 1인칭 시점)은 계획형 대본과 부딪히니 소재 검수 단계에서 사람이 걸러야 함**.

```shell
sh webui.sh
# http://127.0.0.1:8501 접속 → 커스텀 스크립트 입력란에 대본 붙여넣기 → 합성까지 실행
```

### 3-2. 방문완료 소재(나카메구로·성수동 등) → 소재/자막 보조로만

원칙 2가 "방문완료 소재는 직접 촬영본 우선"이라 명시하므로, MPT의 스톡 소재 자동 매칭·합성은 쓰지 않는다. 자막 타임코드 생성 정도만 보조로 활용하고, 최종 합성은 프로스트님이 Premiere에서 직접 촬영본으로 진행(원칙 1).

```shell
uv run python cli.py --video-subject "성수동 임대료가 4년 새 4배 오른 이유" --help
# --help로 커스텀 스크립트/자막만 뽑는 파라미터 확인, 합성은 실행하지 않음
```

## 4. 원칙과의 접점 — 실행 전 체크

- **원칙 1(영상 편집은 프로스트 본인 진행)**: "정직한 계획 편"에 한해 MPT 풀 자동 합성을 원칙 1의 명시적 예외로 취급하기로 결정(2026-08-20). 방문완료 소재는 예외 없이 프로스트 본인 편집 유지.
- **원칙 2(공식 API만)**: Pexels/Pixabay/Coverr 소재 소스는 문제없음. 자체 촬영본(방문 완료 소재)을 로컬 폴더에 넣어 쓰는 것도 지원됨(`로컬 소재` 옵션) — 단 방문완료 소재는 3-2절대로 자동 합성 자체를 쓰지 않음.
- **원칙 8(타이포 고정)**: 자막 폰트는 기본값 그대로 두지 말고 Wanted Sans/Pretendard로 교체.
- **원칙 9(정직한 계획 편)**: 미방문 소재(오사카·신촌 등)는 대본 자체를 계획형으로 쓰는 게 우선이고, MPT의 소재 매칭이 "완료형처럼 보이는 화면"(예: 실제 방문 영상처럼 보이는 소재)을 고르지 않도록 소재 선별은 사람이 최종 확인 필요.
- **자동 발행 기능(Upload-Post 연동, TikTok/Instagram/YouTube Shorts 자동 업로드)**: 계정 인증(API Key 발급 등)이 필요한 영역이라 CLAUDE.md 원칙 6(계정인증 대행 금지) 대상 — **이번 설치·설정 단계에서는 다루지 않음.** 발행은 프로스트 본인이 별도로 결정.

## 5. 다음 결정 사항

1. ~~MPT를 어디까지 쓸지~~ → **결정 완료(2026-08-20)**: 정직한 계획 편은 풀 자동, 방문완료 소재는 소재/자막 보조만. 위 3절 참고.
2. LLM Provider 키를 발급해서 커스텀 스크립트 입력 검증용으로만 쓸지, 아예 API 키 없이 로컬 실행만 확인할지.
3. 커스텀 자막 폰트(Wanted Sans/Pretendard) 파일을 `resource/fonts`에 넣는 절차 — 폰트 라이선스 재확인이 `PROGRESS.md` 승인 대기 항목에 남아있어 선행 필요.
4. TTS 보이스 선정 — CLAUDE.md "유튜브 내레이션은 모노톤·단정한 톤(남자 목소리)" 조건에 맞는 Edge TTS 한국어 남성 보이스 확정 필요.
