# 기술 스택 및 선택 이유

## 전체 기술 스택

| 분류 | 기술 | 버전 |
|-----|------|------|
| Language | Java | 17 |
| Framework | Spring Boot | 3.5.x |
| Database | PostgreSQL + pgvector | 16 |
| Cache/Queue | Redis | 7 |
| AI/ML | OpenAI API | - |
| Build | Gradle | 8.x |
| Infra | Docker Compose | - |

---

## 선택 이유

### Java + Spring Boot

**선택:** Java 17 + Spring Boot 3.5

**대안:** Node.js + NestJS, Python + FastAPI

**선택 이유:**
- 목표 회사의 주력 기술 스택이 Java/Spring
- 국내 백엔드 시장에서 가장 높은 수요
- 대규모 트래픽 처리에 검증된 안정성

**트레이드오프:**
- RAG/LLM 생태계는 Python, JS가 더 풍부함
- 개발 속도는 NestJS가 더 빠름
- → 그러나 취업 목표를 우선시

---

### PostgreSQL + pgvector

**선택:** PostgreSQL 16 + pgvector 확장

**대안:** 
- Pinecone (전용 벡터 DB, 클라우드)
- Milvus (오픈소스 벡터 DB)
- Elasticsearch + dense_vector

**선택 이유:**
- 기존 PostgreSQL에 확장만 추가하면 됨
- 별도 인프라 비용 없음
- RDB 데이터와 벡터를 한 곳에서 관리
- 소규모 프로젝트에 충분한 성능

**트레이드오프:**
- 대규모(수백만 벡터)에서는 전용 벡터 DB가 유리
- Pinecone은 관리형이라 운영 부담 적음
- → 현재 규모에서는 pgvector로 충분

**인덱스 선택: IVFFlat vs HNSW**

| 항목 | IVFFlat | HNSW |
|-----|---------|------|
| 빌드 속도 | 빠름 | 느림 |
| 검색 속도 | 보통 | 빠름 |
| 메모리 | 적음 | 많음 |
| 정확도 | 높음 | 매우 높음 |

→ **IVFFlat 선택**: 데이터 규모가 작고, 빌드 속도와 메모리 효율 우선

---

### Redis (Queue)

**선택:** Redis 7 + Spring Data Redis

**대안:**
- RabbitMQ
- Apache Kafka
- DB 기반 Queue (PostgreSQL)

**선택 이유:**
- 임베딩 작업의 비동기 처리 목적
- 단순한 작업 큐에 적합
- Spring과 통합 용이
- 추후 캐싱 용도로도 활용 가능

**트레이드오프:**
- Kafka는 대규모 이벤트 스트리밍에 적합 (오버스펙)
- RabbitMQ는 복잡한 라우팅에 유리 (불필요)
- → 단순 작업 큐 용도로 Redis가 적절

---

### OpenAI API

**선택:** 
- 임베딩: text-embedding-ada-002
- 답변 생성: gpt-3.5-turbo (또는 gpt-4)

**대안:**
- 임베딩: sentence-transformers (오픈소스)
- 답변: Claude API, Llama (로컬)

**선택 이유:**
- ada-002: 가격 대비 성능 우수 ($0.0001/1K tokens)
- gpt-3.5-turbo: 빠른 응답, 저렴한 비용
- API 호출만으로 사용 가능 (인프라 부담 없음)

**트레이드오프:**
- 오픈소스 모델은 비용 없지만 GPU 필요
- gpt-4는 품질 좋지만 10배 비쌈
- → 개인 프로젝트 규모에서 OpenAI API가 합리적

---

## 비용 예측

| 항목 | 월 예상 사용량 | 비용 |
|-----|--------------|------|
| 임베딩 (ada-002) | 100만 토큰 | ~$0.1 |
| 답변 생성 (gpt-3.5) | 50만 토큰 | ~$1 |
| PostgreSQL | Docker 로컬 | 무료 |
| Redis | Docker 로컬 | 무료 |

**월 총 예상 비용: ~$1-2**

---

## 참고 자료

- [pgvector GitHub](https://github.com/pgvector/pgvector)
- [OpenAI Embedding Guide](https://platform.openai.com/docs/guides/embeddings)
- [Spring Data Redis](https://spring.io/projects/spring-data-redis)