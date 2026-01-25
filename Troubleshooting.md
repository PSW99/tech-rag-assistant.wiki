# 트러블슈팅

개발 과정에서 발생한 문제와 해결 방법을 기록합니다.

---

## pgvector 타입 불일치 오류

### 문제

문서 저장 시 임베딩 벡터를 chunks 테이블에 저장할 때 오류 발생
```
ERROR: column "embedding" is of type vector but expression is of type character varying
Hint: You will need to rewrite or cast the expression.
```

### 원인

- Chunk 엔티티에서 embedding 필드를 `String` 타입으로 선언
- JPA가 일반 VARCHAR로 저장 시도
- PostgreSQL pgvector의 `vector` 타입과 불일치
```java
// 기존 코드 (문제)
@Column(columnDefinition = "vector(1536)")
private String embedding;  // JPA가 String으로 처리
```

### 해결

**Native Query 사용하여 직접 캐스팅**
```java
@Modifying
@Query(value = """
    INSERT INTO chunks (document_id, content, embedding, created_at)
    VALUES (:documentId, :content, cast(:embedding as vector), NOW())
    """, nativeQuery = true)
void saveWithEmbedding(@Param("documentId") Long documentId,
                       @Param("content") String content,
                       @Param("embedding") String embedding);
```

### 핵심 포인트

- `cast(:embedding as vector)` 로 명시적 타입 변환
- JPA 엔티티 저장 대신 Native Query 사용
- 검색 쿼리도 동일하게 캐스팅 필요
```java
// 검색 시에도 캐스팅 필요
@Query(value = """
    SELECT c.*, c.embedding <=> cast(:embedding as vector) AS distance
    FROM chunks c
    ORDER BY c.embedding <=> cast(:embedding as vector)
    LIMIT :limit
    """, nativeQuery = true)
List<Object[]> findSimilarChunksRaw(@Param("embedding") String embedding, 
                                     @Param("limit") int limit);
```

### 대안

1. **pgvector Hibernate 타입 라이브러리 사용**
   - `io.hypersistence:hypersistence-utils-hibernate`
   - 커스텀 타입 매핑 제공

2. **JdbcTemplate 직접 사용**
   - 더 세밀한 SQL 제어 가능

### 참고

- [pgvector GitHub](https://github.com/pgvector/pgvector)
- [Hibernate 커스텀 타입](https://vladmihalcea.com/hibernate-custom-types/)

---

## OpenAI API temperature 오류

### 문제
```
BadRequestException: 400: Unsupported value: 'temperature' does not support 0.7 with this model. Only the default (1) value is supported.
```

### 원인

- `gpt-5-mini` 모델이 temperature 파라미터를 지원하지 않음
- 기본값(1)만 허용

### 해결

LlmService에서 temperature 설정 제거
```java
// 수정 전
ChatCompletionCreateParams params = ChatCompletionCreateParams.builder()
        .model(chatModel)
        .addSystemMessage(systemPrompt)
        .addUserMessage(question)
        .maxCompletionTokens(1000L)
        .temperature(0.7)  // 오류 발생
        .build();

// 수정 후
ChatCompletionCreateParams params = ChatCompletionCreateParams.builder()
        .model(chatModel)
        .addSystemMessage(systemPrompt)
        .addUserMessage(question)
        .maxCompletionTokens(1000L)
        // temperature 제거
        .build();
```

### 참고

모델별 지원 파라미터가 다르므로 OpenAI 문서 확인 필요

---

## OpenAI API Quota 초과 오류

### 문제
```
RateLimitException: 429: You exceeded your current quota, please check your plan and billing details.
```

### 원인

- OpenAI 계정에 크레딧이 없음
- 무료 티어 한도 초과

### 해결

1. https://platform.openai.com/account/billing 접속
2. 결제 수단 등록
3. 크레딧 충전 (최소 $5)

### 비용 참고

| 모델 | 가격 |
|-----|------|
| text-embedding-3-small | $0.02 / 1M tokens |
| gpt-4o-mini | $0.15 / 1M input tokens |

테스트 수준이면 $5로 몇 달 사용 가능