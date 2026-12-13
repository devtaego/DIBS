# DIBS

웹툰·웹소설 IP 크라우드펀딩 → 토큰증권(조각) 발행 → 마켓 거래 → 저작권료 배당까지 잇는 조각투자 플랫폼 (KDA 5기 프로젝트, 2026-11).
투자 기능은 모두 **모의투자 모드**로 동작해요. 실제 돈·실제 증권 계좌와 연결되지 않아요.

- **웹 데모 (서버 없이 바로)**: https://devtaego.github.io/DIBS/ — PC에선 휴대폰 틀(390×844), 휴대폰에선 전체 화면
- 시연 기준 시각: **2027-03-02 09:00** (조각투자 제도 개정 시행 이후를 가정)

## 무엇이 들어 있나

| 폴더 | 내용 |
|---|---|
| [`backend/`](backend/) | FastAPI + SQLAlchemy 백엔드 · 엔드포인트 154개 · pytest 103개 · 시드 데이터(`scripts/seed_demo.py`) |
| [`backend/docs/`](backend/docs/) | 기획서 v2.3, API 명세, ERD·돈 흐름, 화면↔API 연결표, 이벤트 스키마, 규칙 결정 기록, `openapi.json` |
| [`app/`](app/) | Expo(React Native, Expo Router, TypeScript) 앱 · 웹 빌드 겸용 · 서버 없는 시연 모드 |
| [`design/`](design/) | 디자인 토큰(`tokens.css`)과 HTML 프로토타입(마스코트 디비) |
| [`docs/`](docs/) | 발표용 시연 화면 11장, 팀 공유 현황, 레퍼런스 모션웹툰, 작업 기록·브랜치 지도 |

## 주요 기능

- **펀딩(청약)**: 작품별 공모 → 조각 단위 청약 → 마감 후 안분 배정, 1인 한도·투자성향 확인
- **발행·상장**: 운영자 패널에서 발행 4단계 → 상장
- **마켓**: 호가창, 시장가·지정가 주문, 체결, 시세 차트
- **배당·정산**: 유료 회차·2차 IP·해외 수익을 규칙대로 작가/투자자/DIBS에 배분, 세후 배당 리포트
- **열람**: 회차 보기(씨앗 결제), 쇼츠(모션코믹), 찜, 출석 리워드
- **증권사 연계(모의)**: 키움 예치금 결제·충전·출금 흉내, 청약 넘기기·웹훅 규격
- 규칙의 원본은 [기획서 v2.3](backend/docs/PLAN-v2.3.md) 3장, 결정 근거는 [DECISIONS-v2.2](backend/docs/DECISIONS-v2.2.md)

## 실행하기

### 1) 앱만 (서버 없음, 권장)

```bash
cd app
npm install
npm run demo          # Expo Go로 QR 스캔 (같은 와이파이가 아니면 npm run demo:tunnel)
```

녹화된 시연 데이터(`app/src/lib/demo-fixtures.json`)로 동작하고 체험 투자자로 자동 로그인돼요. 결과를 지우려면 **MY 맨 아래 "처음 상태로 되돌리기"**.

### 2) 실제 백엔드와 함께

```bash
# 터미널 1: 백엔드
cd backend
bash setup_mac.sh                     # 처음 한 번: 가상환경·패키지·테스트·데모 데이터
DIBS_NOW=2027-03-02T09:00:00 uvicorn app.main:app --host 0.0.0.0 --port 8000

# 터미널 2: 앱
cd app
npm run live                          # 앱이 같은 PC의 8000번 포트를 자동으로 찾음
```

- 테스트: `cd backend && pytest -q`
- 시연 DB 다시 만들기: `cd backend && rm -f dibs.db && python -m scripts.seed_demo`
- 웹 데모 다시 빌드(GitHub Pages): `bash app/scripts/pages_build.sh` → `gh-pages` 브랜치

## 문서

- [기획서 v2.3](backend/docs/PLAN-v2.3.md) · [규칙 결정 기록](backend/docs/DECISIONS-v2.2.md) · [v5.0 규칙과 코드 위치](backend/docs/OPEN_DECISIONS.md)
- [API 명세](backend/docs/API_SPEC.md) · [openapi.json](backend/docs/openapi.json) · [ERD·돈 흐름](backend/docs/ERD.md)
- [화면 ↔ API 연결표](backend/docs/SCREEN_API_MAP.md) · [이벤트 스키마(데이터 분석)](backend/docs/EVENTS.md)
- [앱 실행·시연 데이터](app/README.md) · [디자인](design/README.md) · [팀 공유 앱 현황(11/20)](docs/팀공유-앱현황-20261120.md)
- [작업 기록과 브랜치 지도](docs/HISTORY.md)
