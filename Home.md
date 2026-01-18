# Tech RAG Assistant

기술 블로그/문서를 저장하고, 자연어로 질문하면 RAG 기반으로 답변해주는 개인 지식 관리 서비스

## 프로젝트 목표

개발자가 기술 문서를 읽다가 유용한 내용을 저장하고, 나중에 "그거 어떻게 했더라?"라고 질문하면 저장된 문서 기반으로 답변을 생성해주는 시스템

## 주요 기능

1. **문서 저장**: Chrome Extension으로 웹페이지 텍스트 저장
2. **벡터 임베딩**: 저장된 텍스트를 OpenAI API로 벡터화
3. **유사도 검색**: 질문과 관련된 문서를 pgvector로 검색
4. **RAG 답변 생성**: 검색된 문서를 컨텍스트로 LLM이 답변 생성

## 문서 목록

- [Architecture](./Architecture) - 시스템 아키텍처
- [Tech Stack](./Tech-Stack) - 기술 스택 및 선택 이유
- [Database Schema](./Database-Schema) - DB 설계