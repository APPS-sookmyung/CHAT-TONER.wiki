# 2025-CHATTONER-Server API 문서

## 프로젝트 개요

ChatToner는 개인화된 톤 변환 시스템으로, 다음과 같은 아키텍처로 구성됩니다:

- **Client**: React 애플리케이션 (포트 3000)
- **NestJS Gateway**: API 게이트웨이 (포트 4000)
- **Python Backend**: FastAPI 기반 ML/AI 처리 (포트 5001)

클라이언트 배포 URL: https://client-184664486594.asia-northeast3.run.app

## 전체 API 엔드포인트 목록

**Base URL**: `http://localhost:5001/api/v1`

### 톤 변환 (Conversion)
| 메서드 | 엔드포인트 | 설명 | 요청 타입 |
|--------|------------|------|----------|
| POST | `/conversion/convert` | 텍스트 톤 변환 | ConversionRequest |
| POST | `/conversion/feedback` | 변환 결과 피드백 | FeedbackRequest |

### 기업용 프로토콜 준수 여부 품질 분석 (Quality)
| 메서드 | 엔드포인트 | 설명 | 요청 타입 |
|--------|------------|------|----------|
| POST | `/quality/company/analyze` | 기업용 품질 분석 (LangGraph 에이전트) | QualityAnalysisRequest |
| POST | `/quality/analyze` | 기본 품질 분석 (규칙 기반) | QualityRequest |

### 문서 관리 (Documents)
| 메서드 | 엔드포인트 | 설명 | 요청 타입 |
|--------|------------|------|----------|
| POST | `/documents/upload` | 문서 업로드 | multipart/form-data |
| GET | `/documents/` | 문서 목록 조회 | - |
| DELETE | `/documents/{document_id}` | 문서 삭제 | - |

### 기업 문서 관리 (Company Documents)
| 메서드 | 엔드포인트 | 설명 | 요청 타입 |
|--------|------------|------|----------|
| POST | `/company/documents/upload` | 기업 문서 업로드 | multipart/form-data |
| GET | `/company/documents/` | 기업 문서 목록 조회 | - |
| DELETE | `/company/documents/{document_id}` | 기업 문서 삭제 | - |

### 지식베이스 (Knowledge Base)
| 메서드 | 엔드포인트 | 설명 | 요청 타입 |
|--------|------------|------|----------|
| POST | `/kb/upload` | 지식베이스 문서 업로드 | multipart/form-data |
| POST | `/kb/query` | 지식베이스 검색 | KBQueryRequest |

### 사용자 프로필 및 피드백 (User Profile & Feedback)
| 메서드 | 엔드포인트 | 설명 | 요청 타입 |
|--------|------------|------|----------|
| POST | `/feedback` | 변환 결과 평가 | FeedbackRequest |
| GET | `/profile/{user_id}` | 프로필 조회 | - |
| PUT | `/profile/{user_id}/negative-prompts` | 네거티브 프롬프트 수정 | NegativePromptUpdate |

### 제안 및 재작성 (Suggest)
| 메서드 | 엔드포인트 | 설명 | 요청 타입 |
|--------|------------|------|----------|
| POST | `/suggest/rewrite` | 텍스트 재작성 제안 | RewriteRequest |
| POST | `/suggest/improve` | 텍스트 개선 제안 | ImprovementRequest |

### 기업 프로필 및 설문조사 (Company Profile & Surveys)
| 메서드 | 엔드포인트 | 설명 | 요청 타입 |
| POST | `/surveys/company/{company_id}` | 기업용 설문조사 및 프로필 생성 | CompanySurvey |

### 프로토콜 구축용 설문조사 (Surveys)
| 메서드 | 엔드포인트 | 설명 | 요청 타입 |
|--------|------------|------|----------|
| POST | `/surveys/` | 설문조사 생성 | SurveyCreateRequest |
| GET | `/surveys/{survey_id}` | 설문조사 조회 | - |
| POST | `/surveys/{survey_id}/responses` | 설문 응답 제출 | SurveyResponseRequest |

### 피드백 (Feedback)
| 메서드 | 엔드포인트 | 설명 | 요청 타입 |
|--------|------------|------|----------|
| POST | `/feedback/` | 피드백 제출 | FeedbackRequest |
| GET | `/feedback/` | 피드백 목록 조회 | - |

### 시스템 상태 (Health)
| 메서드 | 엔드포인트 | 설명 | 요청 타입 |
|--------|------------|------|----------|
| GET | `/health/` | 서버 상태 확인 | - |

## NestJS Gateway 노출 엔드포인트

현재 NestJS Gateway에서 노출되는 엔드포인트:

**Base URL**: `http://localhost:4000`

| 게이트웨이 경로 | 백엔드 경로 | 설명 |
|----------------|-------------|------|
| POST `/conversion/convert` | `/api/v1/conversion/convert` | 톤 변환 |
| POST `/feedback` | `/api/v1/feedback/` | 피드백 제출 |


## 테스트 방법

### 1. Python Backend 직접 테스트
```bash
# FastAPI 서버 시작
cd python_backend
python main.py

# 예시: 톤 변환 테스트
curl -X POST "http://localhost:5001/api/v1/conversion/convert" \
  -H "Content-Type: application/json" \
  -d '{"text": "안녕하세요", "target_tone": "formal"}'
```

### 2. NestJS Gateway 통해 테스트
```bash
# NestJS Gateway 서버 시작
npm run start:dev

# 예시: 게이트웨이를 통한 톤 변환
curl -X POST "http://localhost:4000/conversion/convert" \
  -H "Content-Type: application/json" \
  -d '{"text": "안녕하세요, 팀장님", "target_tone": "formal"}'
```

## 개발 환경 설정

### 서비스 실행 순서
1. Python Backend: `cd python_backend && python main.py`
2. NestJS Gateway: `npm run start:dev`
3. Client: `cd client && npm run dev`

### Docker 환경
```bash
docker-compose up -d
```

## 참고사항

- 모든 API는 JSON 형식의 요청/응답을 사용합니다
- 파일 업로드는 `multipart/form-data` 형식을 사용합니다
- 에러 응답은 FastAPI 표준 형식을 따릅니다
- 인증이 필요한 엔드포인트는 별도 명시되지 않았으나, 실제 운영 시 추가 필요