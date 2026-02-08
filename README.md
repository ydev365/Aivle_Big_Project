# EdTech - AI 기반 학습 관리 플랫폼

학생의 집중도와 감정을 실시간으로 분석하고, AI 기반 퀴즈 생성 및 학습 관리 기능을 제공하는 종합 에듀테크 플랫폼입니다.

## 목차

- [프로젝트 개요](#프로젝트-개요)
- [주요 기능](#주요-기능)
- [기술 스택](#기술-스택)
- [시스템 아키텍처](#시스템-아키텍처)
- [프로젝트 구조](#프로젝트-구조)
- [설치 및 실행](#설치-및-실행)
- [API 엔드포인트](#api-엔드포인트)
- [환경 변수 설정](#환경-변수-설정)

## 프로젝트 개요

본 프로젝트는 온라인 학습 환경에서 학생들의 학습 효과를 극대화하기 위해 개발된 AI 기반 에듀테크 플랫폼입니다. 실시간 집중도 분석, 감정 인식, AI 퀴즈 생성 등 첨단 기술을 활용하여 개인화된 학습 경험을 제공합니다.

### 핵심 가치

- **실시간 학습 분석**: 웹캠을 통한 학생의 집중도와 감정 상태 실시간 모니터링
- **AI 기반 콘텐츠 생성**: GPT를 활용한 자동 퀴즈 생성 및 강의 요약
- **데이터 기반 인사이트**: 학습 패턴 분석을 통한 맞춤형 피드백 제공
- **통합 학습 관리**: 강의, 과제, Q&A를 한 곳에서 관리

## 주요 기능

### 1. AI 집중도 분석

- **감정 인식**: FER2013 모델을 활용한 7가지 감정 분류 (행복, 중립, 슬픔, 분노, 공포, 혐오, 놀람)
- **시선 추적**: 학생의 시선 방향 분석을 통한 집중도 측정
- **실시간 피드백**: 집중도 저하 시 알림 및 개선 제안

### 2. AI 퀴즈 생성

- **RAG 기반 퀴즈**: 강의 내용을 기반으로 맥락에 맞는 퀴즈 자동 생성
- **다양한 문제 유형**: 객관식(MCQ) 및 OX 문제 지원
- **품질 필터링**: AI가 생성한 문제의 교육적 가치 검증
- **타임스탬프 연동**: 문제와 관련된 강의 구간 자동 태깅

### 3. 강의 관리

- **코스 관리**: 강좌 생성, 수정, 삭제 및 학생 등록 관리
- **비디오 스트리밍**: Shaka Player를 활용한 고품질 영상 재생
- **강의 요약**: AI를 통한 강의 내용 자동 요약
- **학습 일정**: 캘린더 기반 학습 스케줄 관리

### 4. 커뮤니티

- **Q&A 게시판**: 학생 질문 및 강사 답변 시스템
- **공지사항**: 강좌별 공지사항 관리
- **댓글 시스템**: 토론 및 피드백을 위한 댓글 기능
- **파일 업로드**: 최대 20MB 파일 첨부 지원

### 5. 관리자 대시보드

- **KPI 모니터링**: 핵심 성과 지표 실시간 추적
- **분석 차트**: 집중도, 출석률, 시험 점수 시각화
- **학생 성과 관리**: 개별 학생 학습 현황 상세 조회
- **주간 트렌드**: 학습 패턴 및 참여도 추이 분석

## 기술 스택

### Frontend

| 기술 | 버전 | 용도 |
|------|------|------|
| React | 19.1.0 | UI 프레임워크 |
| Tailwind CSS | 3.4.17 | 스타일링 |
| React Router | 7.6.3 | 라우팅 |
| Axios | 1.11.0 | HTTP 클라이언트 |
| Chart.js | 4.5.0 | 데이터 시각화 |
| Recharts | 3.1.2 | 차트 컴포넌트 |
| Framer Motion | 12.23.6 | 애니메이션 |
| React Webcam | 7.2.0 | 웹캠 연동 |
| Shaka Player | 4.15.8 | 비디오 스트리밍 |

### Backend

| 서비스 | 기술 | 포트 | 용도 |
|--------|------|------|------|
| edtech-backend | Spring Boot 3.5.3 | 8080 | 메인 API 서버 |
| edtech-gpt-backend | Spring Boot 3.5.4 | 8081 | GPT 채팅 서비스 |
| edtech-aiquizbackend | FastAPI (Python) | 8082 | AI 퀴즈 생성 |
| edtech-noticeboard | Spring Boot 3.5.4 | 8083 | 게시판 서비스 |
| attention-model-service | FastAPI (Python) | 8084 | 집중도 분석 |

### Database

| 데이터베이스 | 용도 |
|--------------|------|
| MariaDB | 메인 데이터 저장소 |
| ChromaDB | 벡터 임베딩 저장 (RAG) |

### AI/ML

- **OpenAI GPT**: 퀴즈 생성 및 채팅
- **FER2013 Model**: 감정 인식
- **TensorFlow/Keras**: 딥러닝 모델
- **ChromaDB**: 벡터 데이터베이스 (RAG)

## 시스템 아키텍처

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Frontend (React)                            │
│                        http://localhost:3000                        │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
        ▼                      ▼                      ▼
┌───────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  Main Backend │    │  GPT Backend    │    │ Noticeboard     │
│  (Spring Boot)│    │  (Spring Boot)  │    │ (Spring Boot)   │
│  :8080        │    │  :8081          │    │ :8083           │
└───────┬───────┘    └────────┬────────┘    └────────┬────────┘
        │                     │                      │
        │            ┌────────┴────────┐             │
        │            ▼                 ▼             │
        │   ┌─────────────────┐ ┌──────────────┐    │
        │   │ AI Quiz Backend │ │  Attention   │    │
        │   │ (FastAPI)       │ │  Service     │    │
        │   │ :8082           │ │  (FastAPI)   │    │
        │   └────────┬────────┘ └──────┬───────┘    │
        │            │                 │             │
        ▼            ▼                 ▼             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         MariaDB / ChromaDB                          │
└─────────────────────────────────────────────────────────────────────┘
```

## 프로젝트 구조

```
AivleBigProject/
├── edtech-frontend/                    # React 프론트엔드
│   ├── src/
│   │   ├── components/                 # 재사용 컴포넌트
│   │   │   ├── Admin/                 # 관리자 대시보드
│   │   │   │   └── charts/            # 차트 컴포넌트
│   │   │   └── ...
│   │   ├── pages/                     # 페이지 컴포넌트
│   │   │   ├── admin/                 # 관리자 페이지
│   │   │   ├── notice/                # 공지사항 페이지
│   │   │   └── qna/                   # Q&A 페이지
│   │   ├── api/                       # API 클라이언트
│   │   ├── utils/                     # 유틸리티 함수
│   │   └── App.js                     # 메인 라우팅
│   └── package.json
│
├── edtech-backend/                     # 메인 백엔드 (Spring Boot)
│   └── src/main/java/com/edtech/
│       ├── controller/                # REST API 컨트롤러
│       ├── entity/                    # JPA 엔티티
│       ├── dto/                       # 데이터 전송 객체
│       ├── service/                   # 비즈니스 로직
│       └── config/                    # 설정 클래스
│
├── edtech-noticeboard/                 # 게시판 서비스 (Spring Boot)
│   └── src/main/java/com/edtech/
│       ├── controller/                # 게시판 API
│       ├── entity/                    # 게시글, 댓글 엔티티
│       └── config/                    # JWT, 보안 설정
│
├── edtech-gpt-backend/                 # GPT 채팅 서비스 (Spring Boot)
│   └── src/main/java/com/edtech/
│       ├── controller/                # 채팅 API
│       ├── service/                   # GPT 연동 서비스
│       └── dto/                       # 요청/응답 DTO
│
├── edtech-aiquizbackend/               # AI 퀴즈 서비스 (FastAPI)
│   ├── app/
│   │   ├── api/                       # API 엔드포인트
│   │   ├── models/                    # Pydantic 모델
│   │   └── services/                  # 퀴즈 생성 로직
│   │       ├── quiz_service.py        # 퀴즈 생성
│   │       ├── rag_service.py         # RAG 구현
│   │       └── vectordb_chroma.py     # ChromaDB 연동
│   └── requirements.txt
│
└── attention-model-fastapi-service/    # 집중도 분석 서비스 (FastAPI)
    ├── app/
    │   ├── routers/                   # API 라우터
    │   │   ├── emotion.py             # 감정 분석
    │   │   ├── gaze.py                # 시선 추적
    │   │   └── realtime.py            # 실시간 처리
    │   ├── ai/                        # AI 모델
    │   │   ├── emotion_detector.py    # 감정 인식
    │   │   └── gaze_tracker.py        # 시선 추적
    │   └── models/
    │       └── fer2013_emotion_model.h5  # 사전학습 모델
    └── docker-compose.yml
```

## 설치 및 실행

### 사전 요구사항

- Node.js 18+ 및 npm
- Java 17
- Python 3.8+
- MariaDB 8.0
- Docker & Docker Compose (선택사항)

### 1. 데이터베이스 설정

```bash
# MariaDB에서 데이터베이스 생성
mysql -u root -p

CREATE DATABASE edtech;
CREATE DATABASE noticeboard;
CREATE DATABASE focus_analysis;
```

### 2. Frontend 실행

```bash
cd edtech-frontend
npm install
npm start
# http://localhost:3000 에서 실행
```

### 3. Main Backend 실행

```bash
cd edtech-backend
./gradlew build
./gradlew bootRun
# http://localhost:8080 에서 실행
```

### 4. Noticeboard 서비스 실행

```bash
cd edtech-noticeboard
./gradlew build
./gradlew bootRun
# http://localhost:8083 에서 실행
```

### 5. GPT Backend 실행

```bash
cd edtech-gpt-backend
./gradlew build
./gradlew bootRun
# http://localhost:8081 에서 실행
```

### 6. AI Quiz Backend 실행

```bash
cd edtech-aiquizbackend
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --host 127.0.0.1 --port 8082 --reload
```

### 7. Attention Analysis 서비스 실행

```bash
cd attention-model-fastapi-service

# Docker로 MySQL 실행
docker-compose up -d

# Python 환경 설정
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --host 127.0.0.1 --port 8084 --reload
```

## API 엔드포인트

### 인증 API (Main Backend - :8080)

| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/api/auth/login` | 로그인 |
| POST | `/api/auth/register` | 회원가입 |

### 강좌 API (Main Backend - :8080)

| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/api/courses` | 강좌 목록 조회 |
| POST | `/api/courses` | 강좌 생성 |
| GET | `/api/classes` | 클래스 목록 조회 |
| GET | `/api/class/{classId}/students` | 클래스 학생 목록 |

### 집중도 분석 API (Attention Service - :8084)

| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/api/score/emotion` | 감정 점수 계산 |
| POST | `/api/analyze/emotion/image` | 이미지 감정 분석 |
| POST | `/api/score/gaze` | 시선 추적 분석 |
| POST | `/api/score/final` | 최종 집중도 점수 |
| POST | `/api/score/feedback` | 피드백 생성 |

### 퀴즈 API (AI Quiz Service - :8082)

| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/llm/quiz-from-intervals` | 강의 구간 기반 퀴즈 생성 |

### 게시판 API (Noticeboard Service - :8083)

| Method | Endpoint | 설명 |
|--------|----------|------|
| GET/POST | `/api/notices` | 공지사항 관리 |
| GET/POST | `/api/qna` | Q&A 관리 |
| POST | `/api/qna/{postId}/comments` | 댓글 작성 |

## 환경 변수 설정

### edtech-backend (application.yaml)

```yaml
spring:
  datasource:
    url: jdbc:mariadb://localhost:3306/edtech
    username: your_username
    password: your_password

jwt:
  secret: your_jwt_secret_key
  expiration: 3600000

llm:
  service:
    url: http://127.0.0.1:8082
```

### edtech-aiquizbackend (.env)

```env
OPENAI_API_KEY=your_openai_api_key
EMBEDDING_MODEL=text-embedding-ada-002
CHROMA_HOST=localhost
CHROMA_PORT=8000
DATABASE_URL=mysql+pymysql://root:password@localhost:3306/edtech
```

### edtech-gpt-backend (application.yaml)

```yaml
gpt:
  api:
    key: your_openai_api_key
    temperature: 0.7
    max-tokens: 1024
```

## 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다.

## 기여

프로젝트에 기여하고 싶으시다면 Pull Request를 보내주세요.

---

**Developed by AIVLE Team 17**
