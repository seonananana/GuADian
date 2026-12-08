> [!NOTE] 
> **Work in progress.**

---

# GuADian

시니어의 안전한 디지털 일상을 지키는 광고 안심 서비스

> 화면의 광고를 테두리로 표시, 광고가 데려간 곳이 위험하면 진입 전 차단, 그 기록을 가족(보호자)에게 전달.

![Android](https://img.shields.io/badge/Android-Kotlin%20%7C%20minSdk%2026-5DBE8C?logo=android&logoColor=white&labelColor=24292F)
![FastAPI](https://img.shields.io/badge/FastAPI-Python%203.10%2B-4BA39A?logo=fastapi&logoColor=white&labelColor=24292F)
![Claude](https://img.shields.io/badge/Claude-haiku%204.5-D08A70?logo=anthropic&logoColor=white&labelColor=24292F)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Firestore%20%7C%20FCM-E3BD5A?logo=firebase&logoColor=white&labelColor=24292F)

---

## Table of Contents

1. [Why](#1-why)
2. [What It Does](#2-what-it-does)
3. [System Components](#3-system-components)
4. [Tech Stack](#4-tech-stack)
5. [Architecture](#5-architecture)
6. [Quick Start](#6-quick-start)
7. [API](#7-api)
8. [Environment Variables](#8-environment-variables)
9. [Verification](#9-verification)
10. [Deployment Status](#10-deployment-status)
11. [Project Notes](#11-project-notes)
12. [Model Evaluation & Fine-tuning](#12-model-evaluation--fine-tuning)
13. [Docs](#13-docs)

---

## 1. Why

시니어가 모바일에서 만나는 위험은 낯선 앱이나 수상한 문자에만 있지 않습니다. 기사, 검색 결과, 쇼핑 화면 안에 섞인 광고도 사칭 사이트, 개인정보 입력 폼, APK 설치 유도, 투자 권유 페이지로 이어질 수 있습니다.

GuADian의 기준은 광고 제거가 아니라 광고 인지 보조입니다. 화면의 광고는 테두리로 표시하고, 사용자가 광고를 누른 순간에는 도착지를 판정해 위험한 흐름만 진입 전에 멈춥니다. 위험 기록은 보호자 화면과 알림으로 이어져 사후 확인까지 연결됩니다.

---

## 2. What It Does

**01 광고 감지**

광고 라벨, iframe/id, 광고망 도메인으로 화면 속 광고 영역을 찾고 파란 테두리로 표시합니다. 투터치 보호는 사용자 선택 기능으로, 켜 두면 첫 터치에 "한 번 더 누르면 열려요" 칩으로 광고임을 알려 주고 4초 안 두 번째 터치가 들어올 때 진입을 허용합니다. 광고주 관점에서도 정상 광고 노출과 사용자가 의도한 클릭 흐름은 유지하며, 광고 제거·숨김·클릭 조작은 하지 않습니다.

**02 광고 판별**

미리 읽힌 광고는 `/peek` 기록으로 클릭 전부터 판별해 고위험이면 빨간 테두리와 마스킹을 적용합니다. 새 광고처럼 판별 시간이 필요한 경우에는 광고 클릭 직후 도착지를 서버에 보내고 "확인 중" 쉴드로 사용자를 잠시 멈춥니다. 서버는 차단 목록, 이전 판정, 공식 도메인, 도메인 등록일, 페이지 본문과 신호를 함께 보고, Claude가 `LOW`(안전) / `MEDIUM`(주의) / `HIGH`(위험) / `UNKNOWN`(확인 불가) 레벨로 광고를 판별합니다.

**03 광고 개입**

판정 결과에 따라 개입 강도를 나눕니다. `LOW`는 쉴드를 걷고 원래 흐름으로 돌려보내며, `MEDIUM`과 `UNKNOWN`은 "돌아가기"와 "그래도 보기"를 함께 제공합니다. `HIGH`와 스토어 밖 APK 설치 유도는 "돌아가기"만 허용해 진입을 막습니다. 여러 광고가 함께 떠 있으면 닫을 수 있는 광고를 한 번에 정리합니다.

**04 보호 결과 전달**

위험 이벤트는 보호 결과로 정리되어 어르신과 보호자에게 각각 전달됩니다. 어르신은 홈과 안심 요약에서 되돌린 일, 막은 설치, 광고 표시 횟수만 간단히 확인합니다. 보호자는 실시간 기록으로 오늘의 보호 상태, 이벤트 상세, 주간 리포트를 확인하고 필요한 경우 대응합니다. 고위험은 항상 푸시 알림을 보내며, 중위험은 14일 안에 같은 사이트를 다시 만났을 때만 알립니다.

### Screens

| 광고 감지 | 광고 판별 | 광고 개입 | 보호 결과 전달 |
| :-: | :-: | :-: | :-: |
| 클릭 전 | 클릭 중 | 클릭 후 | 사용자-보호자 |
| <img src="docs/images/before-click.jpg" width="180"> |  |  |  |

---

## 3. System Components

`app/`은 접근성 서비스, 광고 감지, 쉴드 UI, 가족 화면을 담당합니다. `server/`는 FastAPI 판정 API, Claude 판정, 캐시, 차단 목록을 맡습니다.

`firebase/`에는 가족 계정 데이터 접근을 제한하는 Firestore 보안 규칙이 있고, `docs/`에는 기능 명세, 판정 기준, 배포 기준, Firebase 설정, 발표 Q&A가 정리되어 있습니다.

---

## 4. Tech Stack

| 분야 | 기술 |
| :-- | :-- |
| 앱 | Kotlin · Android minSdk 26 / targetSdk 36 · AccessibilityService · kotlinx-coroutines |
| 빌드 | JDK 17 · Gradle 8.7 · AGP 8.2.2 · Android SDK 36 |
| 판정 서버 | Python 3.10+ · FastAPI · uvicorn · SQLite |
| AI 판정 | Claude `claude-haiku-4-5` · 프리페치 기반 왕복 1회 판정 |
| 판정 보조 도구 | 페이지 읽기 · 페이지 신호 · 차단 목록 · 판정 기록 · 공식 도메인 · 도메인 등록일 |
| 호스팅 | Azure App Service `https://adalert-judge.azurewebsites.net` |
| 가족 계정 | Firebase Auth · Firestore · FCM |

기본 판정 모드: `JUDGE_ONESHOT=1`

판정 보조 정보 6종 선수집, Claude 초기 프롬프트 주입, 대부분 추가 도구 호출 없는 왕복 1회 판정

에이전트 모드: `JUDGE_ONESHOT=0`, 추가 도구 호출 최대 3회

---

## 5. Architecture

### System Overview

```
```

### Judge Flow

```
```

---

## 6. Quick Start

### App

```bash
git clone https://github.com/SKT-FLY-AI-TEAM-6/GuADian23.git
cd GuADian23

# app/google-services.json 배치 필요
./gradlew assembleDebug

adb install -r app/build/outputs/apk/debug/app-debug.apk
```

접근성 권한: Android 설정 › 접근성 › GuADian 활성화

재설치 기준: 접근성 권한 재활성화 필요

### Server

```bash
cd server
pip install -r requirements.txt

export ANTHROPIC_API_KEY=sk-ant-...
python -m uvicorn main:app --host 0.0.0.0 --port 8000
```

로컬 Firebase 키 없음: 서버 기동 가능, `/notify`만 비활성

앱 기본 서버 주소: `HttpJudge.BASE_URL`

```text
https://adalert-judge.azurewebsites.net
```

로컬 서버 연결: `HttpJudge.kt`의 `BASE_URL` 변경 후 앱 재빌드

---

## 7. API

| Endpoint | Method | Description |
| :-- | :-: | :-- |
| `/health` | GET | 서버 상태, 모델, 판정 모드, FCM 키, 차단 목록 건수 |
| `/peek` | POST | 기존 광고 위험도 조회, 응답 경로 Claude 호출 없음 |
| `/judge` | POST | 실제 광고 도착지 판정 |
| `/notify` | POST | 보호자 FCM 알림 발송 |
| `/recent` | GET | 최근 판정 HTML 확인, 실사용 전 인증 필요 |

### `/judge`

```jsonc
// request
{
  "url": "https://unknown-download.site/x",
  "click_url": "https://www.googleadservices.com/pagead/aclk?...&adurl=..."
}

// response
{
  "risk": "HIGH",
  "type": "blocklist",
  "reason": "악성 사이트로 신고된 곳이에요.",
  "advice": "들어가지 마시고 돌아가세요.",
  "site": "unknown-download.site",
  "at": null // 실제 도착한 등록 도메인 — LLM 판정 경로에서 채움, 빠른 길·공용 호스팅 대조용
}
```

`stream=true` 응답: `application/x-ndjson`

```jsonc
{ "early": true, "risk": "LOW", "site": "shop.example", "at": "shop.example" }
{ "risk": "LOW", "type": "none", "reason": "...", "advice": "...", "site": "shop.example", "at": "shop.example" }
```

### Risk

| 값 | 의미 | 앱 동작 |
| :-- | :-- | :-- |
| `LOW` | 저위험 | 쉴드 해제 |
| `MEDIUM` | 주의 | 돌아가기 / 그래도 보기 |
| `HIGH` | 차단 | 돌아가기만 |
| `UNKNOWN` | 확인 실패 | 확인 불가 안내 + 선택지 |

### Type

```text
impersonation · credentials · apk · personal_info · payment
urgency · investment · contentfarm · unverifiable · none · blocklist
```

`blocklist`: 서버 차단 목록 fast-path 전용

---

## 8. Environment Variables

| 변수 | 기본값 | 설명 |
| :-- | :-- | :-- |
| `ANTHROPIC_API_KEY` | 없음 | Claude API 키 |
| `JUDGE_MODEL` | `claude-haiku-4-5` | 판정 모델 |
| `DB_PATH` | `/home/judgments.db` | 판정 기록 SQLite 경로 |
| `BL_PATH` | `/home/blocklist.db` | 차단 목록 SQLite 경로 — 판정 기록과 분리 (손상 시 빠른 길만 비활성) |
| `FIREBASE_SA_PATH` | `/home/firebase-sa.json` | FCM 서비스 계정 키 |
| `JUDGE_AGENT` | `1` | `0`이면 도구 없는 단일 판정 |
| `JUDGE_ONESHOT` | `1` | 프리페치 기반 왕복 1회 판정 |
| `JUDGE_LLM_STREAM` | `0` | 저위험 조기 통보 스트리밍 |
| `PREJUDGE_DAILY_CAP` | `300` | 클릭 전 백그라운드 판정 하루 상한 |

---

## 9. Verification

### App Preview

```bash
adb shell am start -n com.flyai.adalert/.IntroActivity --ez preview true --es screen home
```

### Overlay Preview

```bash
adb shell am broadcast -p com.flyai.adalert -a com.flyai.adalert.PREVIEW --es screen high
```

지원 `screen` 값:

```text
working · medium · high · apk · mask · unmask · bar · skip · unpin
```

### Logs

```bash
adb logcat -s AdDetectService Shield NavGuard Judge HttpJudge Family PushService GuADian
```

### Server Tests

```bash
cd server

python test_agent.py
python test_prejudge.py
python smoke.py [llm]
python smoke_stream.py
python smoke_cachekey.py
python eval.py --server http://127.0.0.1:8000
python eval.py --server http://127.0.0.1:8000 --fresh --stream
```

---

## 10. Deployment Status

현재 앱은 APK 직접 설치 기준이며 스토어에는 등록되어 있지 않습니다. 판정 서버는 Azure App Service에 수동 zip 배포되고, 가족 계정은 Firebase Auth, Firestore, FCM 조합을 사용합니다.

실사용 전 보강 대상은 `/judge`, `/recent` 인증입니다. 현재는 시연 단계 기준이며, 상용 전 App Check 또는 앱 토큰 적용 필요 상태입니다. Android 단위 테스트는 없고 실기기·ADB 검증 중심입니다.

배포 기준: [docs/deploy.md](docs/deploy.md)

---

## 11. Project Notes

광고 제거가 아닌 광고 표시 중심 설계입니다. 정상 광고 클릭은 차단하지 않고, 위험 판정은 광고가 데려간 최종 도착지를 기준으로 합니다.

트래커·광고망 URL은 클릭 전 선열기하지 않습니다. 검색 결과 보호는 서버 없는 온디바이스 규칙 판정이며, 보호자 알림에는 차단된 악성 사이트 주소를 직접 노출하지 않습니다.

`UNKNOWN`은 사이트의 성질이 아니라 판정 실패 상태이므로 캐시 대상이 아닙니다.

---

## 12. Model Evaluation & Fine-tuning

운영 판정 모델(`claude-haiku-4-5`)을 고르고 검증하기 위한 실험은 별도 독립 저장소
[GuADian23-model-compare](https://github.com/SKT-FLY-AI-TEAM-6/GuADian23-model-compare)에서
진행했습니다. 실제 판정에 쓰인 것과 동일한 고정 입력(`tool_outputs` 스냅샷, 봉인된 판정
기준)으로 Claude / Gemini / OpenAI를 비교하고, 이후 오픈웨이트 모델(Qwen) 파인튜닝까지 같은
기준으로 이어 붙였습니다.

### 3사 모델 비교

같은 입력·같은 판정 기준으로 세 provider를 돌려 `results/merged/compare_*.jsonl`로
병합하고, 사람이 확정한 정답(gold)과 대조해 정확도를 냅니다. 일치율(셋이 서로 얼마나
같은가)과 정확도(누가 더 맞는가)를 구분하고, gold 251건 중 220건이 3사 합의로 자동
확정된 순환 구간이라 **사람이 직접 확정한 29건**에서만 변별력이 나옵니다.

| 모델 | 정확도 (사람 확정 29건, 3클래스) |
| :-- | --: |
| `gemini-3.1-pro-preview` | 21 / 29 · 72.4% |
| `claude-haiku-4-5` (운영 모델) | 16 / 29 · 55.2% |
| `gpt-5` | 15 / 29 · 51.7% |

등급(LOW < MEDIUM < HIGH)에 순서가 있어 정확도와 별도로 미탐·과탐을 나눠 보고, 스키마를
못 지킨 응답(`parse_fail`)은 오답이 아니라 분모에서 제외해 판단력과 형식 실패를 분리합니다.

### Qwen 파인튜닝용 학습셋

같은 gold 데이터를 LOW 대 MEDIUM·HIGH 2클래스로 묶어 학습셋을 만들고, Qwen 등 오픈웨이트
모델의 파인튜닝용으로 `train` / `val` / `test`(label×source 계층 분할, 5-fold)로 내보냅니다.
입력은 3사에 실제로 보낸 프롬프트와 **문자 단위로 동일**하게 유지해(Qwen 계열은 컨텍스트가
넉넉해 자르지 않음) 위 3사 비교표와 같은 기준에서 점수를 낼 수 있게 했습니다.

```bash
python build_trainset.py --tag 0831
python export_qwen.py --out share/qwen_0831
```

학습·평가 데이터는 페이지 본문 원문을 담고 있어 저장소에 커밋하지 않고 팀 내부로만
전달합니다. 자세한 설계와 채점 기준은 위 저장소의 README를 참고하세요.

---

## 13. Docs

- <kbd>「기능 명세」</kbd> - [docs/spec.md](docs/spec.md)
- <kbd>「광고 판정 기준」</kbd> - [docs/judge.md](docs/judge.md)
- <kbd>「UI 구현 현황」</kbd> - [docs/figma.md](docs/figma.md)
- <kbd>「Firebase 설정」</kbd> - [docs/firebase.md](docs/firebase.md)
- <kbd>「Azure 배포 기준」</kbd> - [docs/deploy.md](docs/deploy.md)
- <kbd>「발표 Q&A」</kbd> - [docs/presentation-qa.md](docs/presentation-qa.md)
- <kbd>「협업 규칙」</kbd> - [docs/convention.md](docs/convention.md)
