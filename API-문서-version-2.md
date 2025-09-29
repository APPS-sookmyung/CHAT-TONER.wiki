## 📋 전체 기능 리스트 (대분류/중분류/소분류)

### 1. 🎯 핵심 톤 변환 기능
| 대분류 | 중분류 | 소분류 | 엔드포인트 | 메서드 |
|--------|--------|---------|-----------|---------|
| **톤 변환** | 기본 변환 | 텍스트 톤 변환 | `/api/v1/conversion/convert` | POST |
| | | 변환 테스트 | `/api/v1/conversion/test` | GET |
| | 고급 변환 | 파인튜닝 모델 변환 | `/api/v1/finetune/convert` | POST |
| | | 모델 생성 | `/api/v1/finetune/generate` | POST |
| | | 형식 변환 | `/api/v1/finetune/formal` | POST |
| | | 사용자 요청 변환 | `/api/v1/finetune/user-request` | POST |
| | | 파인튜닝 상태 | `/api/v1/finetune/status` | GET |
| | | 헬스체크 | `/api/v1/finetune/health` | GET |
| | 피드백 시스템 | 피드백 제출 | `/api/v1/feedback/` | POST |
| | | 피드백 통계 | `/api/v1/feedback/stats/{user_id}` | GET |

### 2. 🏢 기업용 품질 분석 (Enterprise)
| 대분류 | 중분류 | 소분류 | 엔드포인트 | 메서드 |
|--------|--------|---------|-----------|---------|
| **품질 분석** | 드롭다운 옵션 | 옵션 조회 | `/api/v1/quality/company/options` | GET |
| | 기업 분석 | 텍스트 품질 분석 | `/api/v1/quality/company/analyze` | POST |
| | | 사용자 피드백 저장 | `/api/v1/quality/company/feedback` | POST |
| | | 최종 텍스트 생성 | `/api/v1/quality/company/generate-final` | POST |
| | 기업 설정 | 설정 상태 확인 | `/api/v1/quality/company/{company_id}/status` | GET |
| | | 테스트 설정 생성 | `/api/v1/quality/company/{company_id}/test-setup` | POST |
| | 품질 분석 | 기본 품질 분석 | `/api/v1/quality_analyze/analyze` | POST |
| | | 개선 제안 | `/api/v1/quality_analyze/suggestions` | POST |

### 3. 📚 문서 및 지식 관리
| 대분류 | 중분류 | 소분류 | 엔드포인트 | 메서드 |
|--------|--------|---------|-----------|---------|
| **문서 관리** | 일반 문서 | 문서 업로드 | `/api/v1/documents/upload` | POST |
| | | 텍스트 문서 처리 | `/api/v1/documents/ingest` | POST |
| | 기업 문서 | 기업 문서 업로드 | `/api/v1/company/documents/upload` | POST |
| | 지식베이스 | KB 문서 업로드 | `/api/v1/kb/upload` | POST |
| | | KB 검색 | `/api/v1/kb/query` | POST |
| | RAG 시스템 | 문서 인제스트 | `/api/v1/rag/ingest` | POST |
| | | RAG 질의응답 | `/api/v1/rag/query` | POST |
| | | RAG 상태 확인 | `/api/v1/rag/status` | GET |
| | | 문법 분석 | `/api/v1/rag/analyze-grammar` | POST |
| | | 표현 제안 | `/api/v1/rag/suggest-expressions` | POST |

### 4. 👤 사용자 프로필 및 개인화
| 대분류 | 중분류 | 소분류 | 엔드포인트 | 메서드 |
|--------|--------|---------|-----------|---------|
| **프로필 관리** | 기본 설정 | 프로필 조회 | `/api/v1/profile/{user_id}` | GET |
| | | 프로필 저장 | `/api/v1/profile` | POST |
| | | 격식도/친근함/감정/직설성 레벨 설정 | `/api/v1/profile` | POST |
| | | 세션별 동적 레벨 조정 | `/api/v1/profile` | POST |
| | 설문조사 | 설문조사 조회 | `/api/v1/surveys/{key}` | GET |
| | | 설문조사 응답 제출 | `/api/v1/surveys/{key}/responses` | POST |
| | | 온보딩 인테이크 | `/api/v1/surveys/onboarding-intake` | GET |
| | | 커뮤니케이션 스타일 분석 | `/api/v1/surveys/onboarding-intake/responses` | POST |
| | | 팀 규모/업무 분야 기반 맞춤화 | `/api/v1/surveys/onboarding-intake/responses` | POST |
| | 학습 기능 | 사용자 피드백 기반 학습 | (내부 프로세스) | - |
| | | 네거티브 프롬프트 관리 | (내부 프로세스) | - |
| | | 선호 표현 패턴 학습 | (내부 프로세스) | - |

### 5. 📝 텍스트 제안 및 개선
| 대분류 | 중분류 | 소분류 | 엔드포인트 | 메서드 |
|--------|--------|---------|-----------|---------|
| **텍스트 개선** | 재작성 제안 | 텍스트 재작성 제안 | `/api/v1/suggest/rewrite` | POST |
| | | 다양한 톤의 대안 제시 | `/api/v1/suggest/rewrite` | POST |
| | | 상황별 적절한 표현 추천 | `/api/v1/suggest/rewrite` | POST |
| | | 문맥 기반 개선안 생성 | `/api/v1/suggest/rewrite` | POST |
| | 품질 향상 | 문법 오류 자동 감지 | `/api/v1/suggest/rewrite` | POST |
| | | 어휘 다양성 개선 제안 | `/api/v1/suggest/rewrite` | POST |
| | | 문장 구조 최적화 | `/api/v1/suggest/rewrite` | POST |
| | | 기본 품질 분석 | `/api/v1/quality_analyze/analyze` | POST |
| | | 개선 제안 | `/api/v1/quality_analyze/suggestions` | POST |
| | 최종본 생성 | 최종 텍스트 생성 | `/api/v1/suggest/finalize` | POST |
| | | 선택된 제안 통합 | `/api/v1/suggest/finalize` | POST |
| | | 일관성 있는 톤 유지 | `/api/v1/suggest/finalize` | POST |
| | | 완성된 텍스트 출력 | `/api/v1/suggest/finalize` | POST |

### 6. 📊 피드백 및 통계
| 대분류 | 중분류 | 소분류 | 엔드포인트 | 메서드 |
|--------|--------|---------|-----------|---------|
| **데이터 수집** | 사용자 피드백 | 피드백 제출 | `/api/v1/feedback/` | POST |
| | | 피드백 통계 조회 | `/api/v1/feedback/stats/{user_id}` | GET |
| | | 만족도 평가 수집 | `/api/v1/feedback/` | POST |
| | | 개선 요청 사항 기록 | `/api/v1/feedback/` | POST |
| | | 기능별 사용 패턴 분석 | `/api/v1/feedback/stats/{user_id}` | GET |
| | 시스템 분석 | API 성능 모니터링 | (내부 프로세스) | - |
| | | 오류 발생 추적 | (내부 프로세스) | - |
| | | 사용량 통계 생성 | `/api/v1/feedback/stats/{user_id}` | GET |

---