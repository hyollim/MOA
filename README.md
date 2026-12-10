# MOA

영수증이나 결제 내역 이미지에서 구독 정보를 추출하고, 등록한 서비스의 요금 변동과 카테고리별 지출을 확인하는 Flutter 앱

## Overview

여러 서비스에 흩어진 구독과 결제 정보를 한곳에서 관리하기 위한 4인 캡스톤디자인 프로젝트

이미지에서 인식한 값을 확인하고 수정해 등록하거나 직접 입력할 수 있으며, 등록한 구독을 바탕으로 다음 결제일과 지출 내역을 확인

## Features

| 기능 | 설명 |
| --- | --- |
| 이미지 등록 | 카메라 촬영 또는 갤러리 이미지 선택 후 결제 정보를 추출하고 확인 화면에서 수정 및 저장 |
| 직접 등록과 구독 목록 | 서비스명, 금액, 시작일, 결제 주기를 입력하고 등록 구독과 다음 결제일을 확인 |
| 요금 변동 리포트 | 구독 중인 서비스의 요금제별 가격을 비교하고 인상 및 인하 항목으로 필터링 |
| 카테고리별 지출 리포트 | 카테고리별 등록 금액과 비중을 도넛 차트와 상세 카드로 표시 |
| 구독 추천 | 등록한 구독과 선택한 카테고리를 바탕으로 더 저렴한 요금제, 대체 서비스, 신규 구독을 제안 |

## Role

- Gemini API를 이용한 영수증 이미지 분석과 결제 항목 추출, JSON 응답 파싱 구현
- OCR 결과 확인 및 수정 화면과 사용자별 Firestore 저장 연동
- 직접 입력 화면과 결제 주기에 따른 다음 결제일 계산 및 저장 구현
- 서비스별 요금 스냅샷 비교와 인상 및 인하 필터 구현
- 카테고리별 등록 금액 집계와 도넛 차트 및 상세 카드 구현

## Architecture

| 흐름 | 처리 과정 |
| --- | --- |
| 이미지 등록 | 이미지 선택 → Gemini API → `OCRResult` → 결과 확인 및 수정 → Firestore |
| 직접 등록 | 구독 정보 입력 → 다음 결제일 계산 → Firestore |
| 요금 변동 | 사용자 구독과 `serviceScrapes` 조회 → 요금제별 스냅샷 비교 → 변동 리포트 |
| 지출 리포트 | 사용자 구독 문서 변경 수신 → 카테고리별 집계 → 도넛 차트와 상세 카드 |

## Technical Implementation

### 영수증 이미지 인식과 JSON 파싱

1. 선택한 이미지를 Base64로 인코딩하고 추출 항목을 지정한 프롬프트와 함께 Gemini 2.0 Flash에 전송
2. 서비스명, 요금제명, 결제 금액, 통화, 결제일, 이용 기간과 카테고리를 JSON으로 요청
3. 응답의 `candidates[0].content.parts`에서 JSON이 담긴 텍스트를 찾아 코드 블록 표기를 제거한 뒤 디코딩
4. JSON 객체 또는 배열의 첫 번째 객체를 `OCRResult`로 변환하고 금액과 날짜의 형식을 정리

금액은 쉼표가 포함된 문자열과 숫자 입력을 정수로 변환하고, 날짜는 ISO 형식과 영문 월 이름 형식을 처리

### 결과 확인과 Firestore 저장

- 서비스명, 요금제, 결제 금액, 통화, 결제일과 지원 카테고리를 확인 화면에 채워 저장 전에 수정할 수 있도록 구성
- 결제 주기는 월간을 기본으로 두고 일간, 주간, 월간, 연간 중 선택
- OCR 등록은 결제일, 직접 등록은 시작일을 기준으로 다음 결제일인 `nextRenewalAt`을 계산
- 두 등록 방식의 데이터를 `users/{uid}/subscriptions`에 저장하고 `source` 필드에 `ocr` 또는 `manual` 기록

### 요금 변동 분석

- 사용자 구독의 서비스명과 `serviceScrapes` 문서 ID의 서비스 키를 소문자로 비교
- 서비스별 문서 ID를 내림차순으로 정렬하고 최근 두 스냅샷에 공통으로 존재하는 `planId`의 금액을 비교
- 변동이 있는 요금제의 이전 가격, 최근 가격, 차액을 표시하고 전체, 인상, 인하 필터 제공

### 카테고리별 지출 리포트

- Firestore의 `snapshots()`로 구독 문서의 변경을 받아 화면에 반영
- 저장된 구독 금액을 카테고리별로 합산하고 금액이 큰 순서로 정렬
- 전체 합계에서 각 카테고리가 차지하는 비율을 계산하고 Flutter `CustomPainter`로 도넛 차트 표시
- 등록 구독 수와 평균 등록 금액을 함께 표시

## Tech Stack

| 영역 | 기술 |
| --- | --- |
| 모바일 앱 | Flutter, Dart, `image_picker` |
| 이미지 인식과 구독 추천 | Gemini API, `http`, `google_generative_ai` |
| 저장 및 실시간 조회 | Firebase Core, Cloud Firestore |
| 시각화 | Flutter `CustomPainter` |
| 환경 설정 | `flutter_dotenv`, FlutterFire CLI |

## Project Structure

```text
lib/
├── main.dart                           앱 진입점과 Firebase 초기화
├── routes/                             화면 이동과 OCR 결과 전달
├── model/ocr_result.dart               OCR 응답 모델과 필드 변환
├── services/                           Gemini 호출과 사용자 구독 조회
└── screens/
    ├── add_subscription/               이미지 등록, 결과 확인, 직접 입력
    ├── subscriptions_screen.dart       사용자 구독 목록
    ├── price_change_report_screen.dart  요금제별 가격 변동
    ├── report_screen.dart               카테고리별 지출과 도넛 차트
    └── recommendations_screen.dart     구독 추천
assets/images/                          구독 서비스 이미지
```

## Getting Started

`pubspec.lock` 기준 Flutter 3.35 이상과 Dart 3.9 이상, Android 개발 환경 필요

```bash
git clone https://github.com/hyollim/MOA.git
cd MOA
```

1. 테스트용 Firebase 프로젝트에 Cloud Firestore와 Android 앱을 등록하고, `lib/firebase_options.dart`와 `android/app/google-services.json`을 해당 프로젝트의 설정으로 구성
2. 프로젝트 루트에 `.env`를 생성하고 `GEMINI_API_KEY` 항목을 추가
3. Android 에뮬레이터나 기기를 연결하고 의존성 설치 후 실행

```bash
flutter pub get
flutter run
```

요금 변동 화면을 확인하려면 `serviceScrapes`에 등록한 서비스명과 일치하는 날짜별 문서 두 건을 준비하고, 각 문서의 `plans`에서 같은 `planId`에 서로 다른 `amount`를 설정

Gemini 2.0 Flash 제공 종료로 OCR과 추천 기능을 실행하려면 지원 모델로 전환 필요 [Gemini API 모델 종료 일정](https://ai.google.dev/gemini-api/docs/deprecations)
