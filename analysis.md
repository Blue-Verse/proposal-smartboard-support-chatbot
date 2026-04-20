# 전자칠판 기술지원 챗봇 앱 구축 — 제안 분석 로그

> 생성일: 2026-04-20
> 공고 URL: https://www.wishket.com/project/154675/

## 1. 공고 파싱 결과

```yaml
job:
  title: "전자칠판 기술지원 챗봇 앱 구축"
  category: "개발/디자인/기획, 안드로이드/iOS, ChatGPT·챗봇, 기타(IT 서비스 구축)"
  budget_range: "15,000,000원"
  duration: "60일"
  applicants: 34
  deadline: "2026-05-01"
  start: "계약 체결 이후, 즉시"
  priorities:
    - "1순위: 금액"
    - "2순위: 일정 준수"
    - "3순위: 산출물 완성도"
  description: |
    전자칠판 AS를 위한 지능형 하이브리드 챗봇 앱(iOS/Android) +
    관리자 웹 + 백엔드 API + 서버 환경 구축.
    과거 AS 기록/매뉴얼(PDF, Excel)을 JSON → Vector DB로 변환하여
    RAG 기반 응답. PDF 특정 페이지 링크·동영상·이미지 등 다양한
    답변 포맷 지원.
  scope:
    - "상세 기획: 챗봇 시나리오 기획, 요구사항 정의, 기능 정의, 화면 설계"
    - "UI/UX 디자인: 사용자용 챗봇 앱 및 관리자 페이지 신규 디자인"
    - "프런트엔드/Client 개발: iOS/Android 하이브리드 앱"
    - "백엔드 개발: RESTful API (키워드 검색 및 시나리오 데이터)"
    - "인프라 구축: Ubuntu 22.04.5 LTS 기존 서버에 웹 서비스 추가"
  requirements:
    chatbot_data:
      - "JSON 기반 AS 데이터 추출/응답 (JSON 스키마 가이드 필요)"
      - "동영상 라이브러리 키워드 검색 연동 → 답변 내 동영상 링크"
    hybrid_app:
      - "챗봇 인터페이스 (텍스트 질문/답변 채팅 UI)"
      - "리치 답변 포맷 — PDF 페이지 링크·동영상·이미지"
    admin_web:
      - "콘텐츠 관리 (PDF/Excel/동영상 업로드 → Vector DB 반영)"
      - "동영상 라이브러리 등록/수정"
  client_questions:
    - "유사한 프로젝트를 수행한 경험이 있다면 무엇입니까?"
  deliverables:
    - "상세 기획서"
    - "UI/UX 디자인 원본 파일"
    - "iOS/Android 앱 및 관리자 페이지 전체 소스 코드"
    - "시스템 전체 소스 코드"
    - "시스템 아키텍처 문서"
  qualifications:
    - "챗봇 서비스 구축 및 상용화 경험"
    - "모바일 앱 하이브리드 개발 역량"
    - "PDF/Excel → JSON 변환 및 챗봇 답변 구현 역량"
  environment: "스마일서브 IDC 물리 서버, Ubuntu 22.04.5 LTS (기존 웹 서비스 운영 중)"
  maintenance: "월 단위 유지보수 예정 (미팅에서 논의)"
  urls:
    - "https://www.wishket.com/project/154315/ (이전 공고 — 로그인 필요, 접근 불가)"
  images: []
```

## 2. URL/이미지 분석

- **URL 분석**: 공고 본문 내 URL은 이전 공고 링크 1건(`https://www.wishket.com/project/154315/`). 위시켓 공고는 로그인이 필요하여 공개 크롤링 불가 — 분석에서 제외. 본 공고 본문이 충분히 상세하여 별도 레퍼런스 없이 스코프 정의 가능.
- **이미지 분석**: 첨부 이미지 또는 외부 디자인(Figma, 목업 이미지 등) 링크 없음.
- **결론**: 추가 레퍼런스 없이 공고 본문 기준으로 스코프·PRD·일정을 산정.

## 3. 실현 가능성 분석 (내부용)

- **프로젝트 유형**: 하이브리드 앱(Flutter) + NestJS 백엔드 + pgvector Vector DB + RAG + Next.js 관리자 웹 + 온프레미스 인프라
- **Feasibility**: 조건부 가능 (모바일 +20% 버퍼)
- **기본 공수(AI 보조 無)**:
  - 기획/설계: 8 M/D
  - 디자인: 10 M/D
  - 앱 개발: 18 M/D
  - 백엔드 + RAG + Vector DB: 18 M/D
  - 관리자 웹: 10 M/D
  - 인프라: 5 M/D
  - QA/배포: 6 M/D
  - **합계: 75 M/D**
- **AI 절감 50% 적용**: 37.5 M/D
- **모바일·RAG 버퍼 +20%**: ≈ 45 M/D
- **달력 일수(1인 기준)**: 45 × (7/5) ≈ 63일
- **클라이언트 예상(60일) vs 산정(63일)**: 3일(5%) 초과 — 20% 이내 → 클라이언트 기간 그대로 사용 가능
- **판정**: 60일 기간으로 제안 가능. 스코프 조정 없이 원안 수행.

## 4. 포트폴리오 매칭

매칭 우선순위: 기술 스택(40%) · 도메인(30%) · 기능(20%) · 규모(10%)

| 순위 | 프로젝트 | 매칭 점수 | 핵심 근거 |
|---|---|---|---|
| 1 | **AI Agent** | 9.0 | RAG 파이프라인 직접 구축, Vector 검색, LLM 오케스트레이션, MCP 연동 — 공고의 핵심 요건(JSON→임베딩→Vector DB→RAG)을 완전히 커버 |
| 2 | **Harmony Link** | 8.5 | Flutter 앱 + NestJS 백엔드 + Next.js 관리자 웹 + 외부 LLM(OpenAI) API 연동 — 공고 기술 구성과 동일 |
| 3 | **Fortune App** | 7.5 | Flutter 크로스플랫폼 앱 3개월 내 기획~스토어 출시 — 60일 일정과 단기 딜리버리 역량 근거 |

차점: Connectin(Flutter + 백엔드 + 관리자 마이크로서비스) · Calendar Share(Flutter B2C 앱).

## 5. 최종 제안 요약

- **지원 금액**: 13,500,000원 (VAT 별도) — 클라이언트 예산 15,000,000원의 90%
- **지원 기간**: 60일 (클라이언트 희망 기간 준수)
- **기술 스택**: Flutter 3.x + NestJS 10 + Next.js 14 + PostgreSQL 16 + pgvector + Docker · Nginx · Ubuntu 22.04
- **핵심 제안 포인트**:
  1. AS 데이터 파이프라인 중심 설계 (JSON 스키마 가이드 제공)
  2. 리치 답변 포맷 렌더링 체계 (text / pdf_link / video_link / image_url 타입 체계)
  3. Flutter 단일 코드베이스 하이브리드 앱 (유지보수 비용 최소화)
  4. 운영 친화적 관리자 페이지 (업로드 → 자동 임베딩 → Vector DB 반영)
  5. 기존 서버 비침해 배포 (Docker + Nginx 리버스 프록시로 격리)
- **우선순위 대응**:
  - 1순위 금액: 예산 90% 수준 제안으로 경쟁력 확보
  - 2순위 일정: Phase 병렬 진행으로 60일 달성
  - 3순위 완성도: 상세 기획서·아키텍처 문서·전체 소스 인계, 1개월 하자 보수 포함

## 6. 최종 산출물 (8단계 출력 전문)

### 6.1 제안서 사이트 URL

https://proposal-router.claude-ai-b27.workers.dev/proposal-smartboard-support-chatbot/

### 6.2 지원 금액

```
13,500,000원
```

### 6.3 지원 기간

```
60일
```

### 6.4 클라이언트 질문 답변

**Q: 유사한 프로젝트를 수행한 경험이 있다면 무엇입니까?**

아래와 같이 본 프로젝트의 핵심 요건(RAG 챗봇 · 하이브리드 앱 · 관리자 웹 · 외부 API 연동)을 모두 커버하는 유사 프로젝트 수행 경험을 보유하고 있습니다.

1) AI 에이전트 · RAG 지식 검색 플랫폼
- 문서 임베딩 → Vector DB 색인 → 질의 임베딩 기반 RAG 검색 → LLM 답변 합성 전 파이프라인 구축·운영
- 본 공고의 핵심인 "PDF/Excel → JSON → Vector DB → 챗봇 응답"과 동일한 파이프라인 경험
- 기술: TypeScript, Claude/OpenAI API, Vector 검색, MCP 표준 연동

2) 멀티플랫폼 관리 플랫폼 (Flutter 앱 + NestJS API + Next.js 관리자 웹)
- Flutter 단일 코드베이스 iOS/Android 앱, NestJS RESTful API 140+ 엔드포인트, Next.js 관리자 웹 동시 구축
- AI 분석 엔진(OpenAI API) 연동, 6개월간 풀스택 딜리버리
- 본 공고 기술 구성(하이브리드 앱 + API + 관리자 웹 + LLM 외부 API)과 동일

3) Flutter 크로스플랫폼 앱 3개월 스토어 출시
- 기획·디자인·개발·iOS/Android 양대 스토어 출시까지 3개월 내 완료
- 305 Dart 파일, Clean Architecture + BLoC/Cubit, 외부 API 연동 및 결과 렌더링
- 본 공고의 60일 일정과 단기 딜리버리 역량 근거

### 6.5 지원 내용

```
안녕하세요, 전자칠판 기술지원 챗봇 앱 구축 프로젝트에 지원합니다.

본 프로젝트에 대한 상세 제안서(견적서, 공수계산서, PRD, 일정, 포트폴리오)를 별도 페이지로 준비하였습니다. 아래 링크에서 확인해 주시면 감사하겠습니다.
▶ 제안서 상세 페이지: https://proposal-router.claude-ai-b27.workers.dev/proposal-smartboard-support-chatbot/
▶ 위시켓 포트폴리오: https://www.wishket.com/partners/p/blueverse1/

---

<프로젝트 진행 제안>

■ 프로젝트 분석
- 24시간 AS 즉각 응대 챗봇 + iOS/Android 하이브리드 앱 + 관리자 웹 + RESTful API + 서버 환경 일괄 구축
- 과거 AS 기록·매뉴얼(PDF, Excel)을 JSON → Vector DB로 색인, RAG 기반 실시간 응답
- 단순 텍스트 외 PDF 특정 페이지 링크·동영상·이미지 등 리치 답변 포맷 지원
- 관리자가 콘텐츠 업로드 시 Vector DB 자동 반영 파이프라인 내재화
- Ubuntu 22.04 물리 서버 기존 웹 서비스와 격리되는 Docker 기반 신규 서비스 추가

■ 작업 일정

[Phase 1] Day 1–10 · 기획 및 설계
- 챗봇 시나리오·요구사항 정의서·기능 정의
- 앱/관리자 화면 설계, JSON 스키마 가이드, API 명세, ERD

[Phase 2] Day 8–18 · UI/UX 디자인
- 앱 UI/UX + 관리자 웹 UI/UX Figma 원본 (Phase 1과 일부 병렬)

[Phase 3] Day 15–40 · 백엔드 · Vector DB 구축
- RESTful API, RAG 엔진, Vector DB 색인 파이프라인, 동영상 라이브러리 매칭 API

[Phase 4] Day 18–50 · 앱 · 관리자 웹 개발
- Flutter 하이브리드 앱(챗봇 UI · 리치 답변 렌더링)
- Next.js 관리자 웹(콘텐츠 업로드 · 동영상 라이브러리 CRUD)

[Phase 5] Day 48–60 · 통합 · 인프라 · QA
- Docker 기반 Ubuntu 서버 배포, 기존 서비스 격리 검증
- 통합 테스트, 성능 튜닝, 스토어 제출, 인수 테스트

■ 마일스톤 및 산출물
- M1(Day 10) 설계 완료: 요구사항 정의서, 화면 설계서, JSON 스키마 가이드, API 명세, ERD
- M2(Day 18) 디자인 확정: 앱/관리자 웹 Figma 원본
- M3(Day 35) 백엔드 α: RAG 응답 API 기본 동작, Vector DB 색인 확인
- M4(Day 50) 통합 β: 앱 질문→답변, 관리자 웹 업로드 정상 동작
- M5(Day 60) 서비스 오픈: 서버 배포 완료, 스토어 제출, 최종 인수 테스트 통과
- 최종 산출물: 상세 기획서, UI/UX Figma 원본, iOS/Android 앱 + 관리자 웹 전체 소스, 시스템 아키텍처 문서, 1개월 하자 보수 포함

■ 미팅 시 협의 필요 사항
- LLM 선택 (OpenAI vs Claude API) 및 응답 품질/비용 기준
- Vector DB 문서 예상 규모 (AS 기록 건수, 매뉴얼 페이지 수)
- 동영상 저장 방식 (자체 서버 / 외부 스트리밍 서비스)
- 관리자 페이지 권한 분리 수준 (단일 관리자 vs 역할 기반)
- 월 단위 유지보수 범위 및 SLA
- 앱스토어·구글플레이 개발자 계정 보유 여부 및 스토어 제출 주체
- Ubuntu 서버 SSH/운영 권한 부여 프로세스

---

<유사 프로젝트 진행 경험>

▶ AI Agent 개발 프레임워크 (47일간 236 커밋)
- 프로젝트 유형: AI · RAG · LLM 오케스트레이션 프레임워크
- 핵심 기능: 문서 임베딩 → Vector 검색 → RAG 응답 · 멀티 LLM 에이전트 오케스트레이션 · MCP 표준 연동
- 유사점: 본 공고의 핵심인 JSON 기반 지식 → 임베딩 → Vector DB → RAG 질의응답 파이프라인을 직접 구축·운영한 경험
- 기술 스택: TypeScript, Claude Agent SDK, React · Hono · Vite, PostgreSQL, MCP

▶ Harmony Link — 멀티플랫폼 관리 플랫폼 (6개월)
- 프로젝트 유형: Flutter 앱 + NestJS API + Next.js 관리자 웹 + AI 분석
- 핵심 기능: 모바일 앱 · 140+ RESTful API 엔드포인트 · 관리자 콘텐츠 관리 · OpenAI API 연동 · AWS CDK 인프라
- 유사점: 하이브리드 앱 + 백엔드 + 관리자 웹 + 외부 LLM API 구성과 구조적으로 동일
- 기술 스택: Flutter, NestJS, Next.js, MySQL, OpenAI API, AWS CDK · Docker

▶ Fortune App — Flutter 크로스플랫폼 앱 (3개월)
- 프로젝트 유형: Flutter iOS/Android 동시 출시 B2C 앱
- 핵심 기능: 외부 API 연동 · 결과 렌더링 · Firebase 통합 · Clean Architecture + BLoC/Cubit
- 유사점: 60일 단기 일정 + 하이브리드 앱 + 외부 API 응답 렌더링 조건을 동일 규모·기간에 완성한 경험
- 기술 스택: Flutter 3.22, Dart, Firebase, Node.js, BLoC · Retrofit · Dio

---

<사용 기술과 툴>

▶ 개발 기술
- 앱: Flutter 3.x (Dart) — iOS/Android 하이브리드
- 백엔드: NestJS 10 (TypeScript), RESTful API
- Vector DB: PostgreSQL 16 + pgvector
- LLM: OpenAI / Claude API (협의 선정)
- 관리자 웹: Next.js 14 + TypeScript
- 인프라: Docker, Nginx, Ubuntu 22.04

▶ 개발 도구 및 인프라
- 버전 관리: GitHub
- CI/CD: GitHub Actions
- 컨테이너: Docker
- 디자인: Figma

▶ 커뮤니케이션
- 일일 진행 공유: Slack 또는 카카오톡
- 주간 미팅: Zoom / Google Meet
- 문서 공유: Notion 또는 Google Docs
- 이슈 트래킹: GitHub Issues
```

### 6.6 관련 포트폴리오 추천

1. **AI Agent 개발 프레임워크** — RAG · Vector DB · LLM 오케스트레이션 직접 구축 (공고 핵심 요건과 완전 일치)
2. **Harmony Link 멀티플랫폼 플랫폼** — Flutter 앱 + NestJS 백엔드 + Next.js 관리자 웹 + OpenAI 연동 동시 구축 (기술 구성 동일)
3. **Fortune App** — Flutter 크로스플랫폼 앱 3개월 내 기획~스토어 출시 (60일 단기 일정 근거)
