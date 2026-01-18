# 데이터베이스 설계

## ERD
```
┌─────────────────────────────────┐       ┌─────────────────────────────────┐
│           documents             │       │            chunks               │
├─────────────────────────────────┤       ├─────────────────────────────────┤
│ id (PK)        BIGSERIAL        │       │ id (PK)        BIGSERIAL        │
│ url            VARCHAR(2048)    │       │ document_id (FK) BIGINT         │
│ title          VARCHAR(500)     │       │ content        TEXT             │
│ original_text  TEXT             │───────│ embedding      VECTOR(1536)     │
│ created_at     TIMESTAMP        │       │ created_at     TIMESTAMP        │
└─────────────────────────────────┘       └─────────────────────────────────┘
```

## 테이블 상세

### documents

저장된 원본 문서 정보

| 컬럼 | 타입 | 제약조건 | 설명 |
|-----|------|---------|------|
| id | BIGSERIAL | PK | 문서 고유 ID |
| url | VARCHAR(2048) | NULLABLE | 원본 페이지 URL |
| title | VARCHAR(500) | NULLABLE | 문서 제목 |
| original_text | TEXT | NOT NULL | 원본 텍스트 전체 |
| created_at | TIMESTAMP | DEFAULT NOW() | 저장 시각 |

**인덱스:**
```sql
CREATE INDEX idx_documents_created_at ON documents(created_at DESC);
```

---

### chunks

청크 단위로 분할된 텍스트와 임베딩 벡터

| 컬럼 | 타입 | 제약조건 | 설명 |
|-----|------|---------|------|
| id | BIGSERIAL | PK | 청크 고유 ID |
| document_id | BIGINT | FK → documents.id | 원본 문서 참조 |
| content | TEXT | NOT NULL | 청크 텍스트 (500자 내외) |
| embedding | VECTOR(1536) | NULLABLE | 임베딩 벡터 (ada-002) |
| created_at | TIMESTAMP | DEFAULT NOW() | 생성 시각 |

**인덱스:**
```sql
-- 벡터 유사도 검색용 (IVFFlat)
CREATE INDEX idx_chunks_embedding ON chunks 
USING ivfflat (embedding vector_cosine_ops) 
WITH (lists = 100);

-- 문서별 청크 조회용
CREATE INDEX idx_chunks_document_id ON chunks(document_id);
```

---

## DDL
```sql
-- pgvector 확장 활성화
CREATE EXTENSION IF NOT EXISTS vector;

-- documents 테이블
CREATE TABLE documents (
    id BIGSERIAL PRIMARY KEY,
    url VARCHAR(2048),
    title VARCHAR(500),
    original_text TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- chunks 테이블
CREATE TABLE chunks (
    id BIGSERIAL PRIMARY KEY,
    document_id BIGINT REFERENCES documents(id) ON DELETE CASCADE,
    content TEXT NOT NULL,
    embedding VECTOR(1536),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 인덱스
CREATE INDEX idx_documents_created_at ON documents(created_at DESC);
CREATE INDEX idx_chunks_document_id ON chunks(document_id);

-- 벡터 인덱스 (데이터 삽입 후 생성 권장)
-- CREATE INDEX idx_chunks_embedding ON chunks 
-- USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);
```

---

## 설계 결정

### 1. documents와 chunks 분리 이유

**대안:** 하나의 테이블에 원본 + 청크 + 벡터 모두 저장

**분리 선택 이유:**
- 원본 텍스트 보존 (나중에 재청킹 가능)
- 청크 전략 변경 시 유연함
- 문서 삭제 시 CASCADE로 청크 자동 삭제

### 2. VECTOR(1536) 차원 수

- OpenAI text-embedding-ada-002 모델의 출력 차원
- 다른 모델 사용 시 변경 필요:
  - OpenAI ada-002: 1536
  - OpenAI text-embedding-3-small: 1536
  - OpenAI text-embedding-3-large: 3072

### 3. ON DELETE CASCADE
```sql
document_id BIGINT REFERENCES documents(id) ON DELETE CASCADE
```

- 문서 삭제 시 관련 청크 자동 삭제
- 데이터 정합성 보장
- 애플리케이션에서 별도 처리 불필요

---

## 쿼리 예시

### 문서 저장
```sql
INSERT INTO documents (url, title, original_text)
VALUES ('https://example.com', 'Spring 가이드', '...')
RETURNING id;
```

### 청크 저장 (임베딩 포함)
```sql
INSERT INTO chunks (document_id, content, embedding)
VALUES (1, 'Spring Boot는...', '[0.1, 0.2, ...]'::vector);
```

### 유사도 검색 (상위 5개)
```sql
SELECT c.id, c.content, d.title, d.url,
       c.embedding <=> '[질문 임베딩]'::vector AS distance
FROM chunks c
JOIN documents d ON c.document_id = d.id
ORDER BY c.embedding <=> '[질문 임베딩]'::vector
LIMIT 5;
```

### 연산자 설명
| 연산자 | 설명 |
|-------|------|
| `<=>` | 코사인 거리 (작을수록 유사) |
| `<->` | 유클리드 거리 (L2) |
| `<#>` | 내적 (음수, 클수록 유사) |

---

## 확장 고려사항

### 추후 추가 가능한 테이블

**tags (태그 관리)**
```sql
CREATE TABLE tags (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) UNIQUE NOT NULL
);

CREATE TABLE document_tags (
    document_id BIGINT REFERENCES documents(id),
    tag_id BIGINT REFERENCES tags(id),
    PRIMARY KEY (document_id, tag_id)
);
```

**users (멀티 유저)**
```sql
ALTER TABLE documents ADD COLUMN user_id BIGINT;
```