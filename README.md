# Smart App 2 — 농산물 서비스 백엔드 실습

이 저장소는 Smart App 계열 팀 프로젝트의 Flutter 앱과 Python API 백엔드 구조를 포함합니다. 현재 저장소 트리에는 계정, 농가, 수확 일정, 상품, 주문, 결제, 배송, 예약 및 품질 검사 관련 모델·라우터·리포지토리가 확인됩니다.

## 프로젝트 개요

농산물 유통 업무를 지원하는 서비스의 앱 및 백엔드 기능을 실습·구현하기 위한 저장소입니다. `smart_app`과의 차이 및 별도 구현 범위는 두 저장소의 코드와 커밋 이력을 대조해 확인해야 합니다.

## 주요 구성

- `lib/` — Flutter 앱 코드
- `backend/app/main.py` — FastAPI 진입점
- `backend/app/routers/` — 인증, 상품, 주문, 수확 일정, 이미지·ML 등 API 라우터
- `backend/app/models/` — 서비스 도메인 데이터 모델
- `backend/app/repositories/` — 데이터 접근 계층
- `backend/app/core/` — 설정, 보안, 데이터베이스 및 공통 기능

## 기술 스택

- Flutter / Dart
- Python / FastAPI
- 관계형 데이터베이스 연동 구조
- REST API

구체적인 DB 엔진, 패키지 버전, ML 모델과 인증 설정은 실제 의존성 및 설정 파일을 확인한 후 확정해야 합니다.

## 실행 방법

### Flutter 앱

```bash
flutter pub get
flutter run
```

### 백엔드

백엔드 의존성 파일과 환경변수를 확인한 후 Python 가상환경에서 실행합니다. 애플리케이션 진입점은 `backend/app/main.py`입니다. DB 접속 정보, 인증 비밀키, 외부 API 키를 먼저 안전하게 설정하세요.

## 유의사항

이 README는 저장소 구조를 바탕으로 작성되었습니다. 앱과 API의 실제 연결, 결제·배송·ML 기능의 완료 여부는 별도 테스트가 필요합니다. `smart_app`과 중복되는 코드나 역할이 있다면 README에 두 저장소의 차이를 명확히 기록하는 것이 좋습니다.

## 회귀 검사 및 앱 버전
이 버전은 세션 복원 및 만료 처리, 점주 메인 셸, 상품·농가 메뉴 흐름에 대한 기존 테스트를 포함합니다. 이전 버전은 [smart_app](https://github.com/bootcamp-team-projects/smart_app)입니다.

```bash
flutter pub get
flutter analyze --no-fatal-infos --no-fatal-warnings
flutter test
```
자동 검사는 실제 API·운영 DB 연결 또는 배포 성공을 보장하지 않습니다.
