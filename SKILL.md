---
name: geo-korea
description: 한국 검색 환경(네이버 AI 브리핑·구글 AI 오버뷰·ChatGPT·Perplexity)에 맞춘 GEO(생성형 엔진 최적화) 및 블로그·웹사이트 감사·리라이팅 스킬. "GEO 진단", "AI 검색 최적화", "블로그 글 GEO", "네이버 상위노출 구조", "llms.txt", "JSON-LD 스키마", "robots.txt AI 크롤러" 요청 시 사용한다.
---

# GEO Korea — 한국형 AI 검색·콘텐츠 최적화 스킬

이 스킬은 웹사이트와 블로그 콘텐츠가 **네이버(Yeti · AI 브리핑), 구글(AI Overviews), ChatGPT Search, Perplexity, Claude** 같은 검색·생성형 AI 엔진에서 정확하게 수집되고 신뢰할 수 있는 출처로 인용되도록 진단하고 개선안을 작성한다.

---

## 핵심 원칙

1. **과장·꼼수 금지**: 키워드 반복(스태핑), 숨김 텍스트, 근거 없는 가짜 통계, AI 저품질 양산은 검색엔진과 AI 모델 모두에서 감점된다. 항상 **사람과 AI 모두에게 명확한 1차 정보**를 최우선으로 둔다.
2. **투트랙 접근**: 사용자가 **블로그/글**을 주면 콘텐츠·인용 구조에 집중하고, **웹사이트/코드/URL**을 주면 기술 GEO + 콘텐츠 GEO를 함께 진단한다.
3. **실행 가능한 출력**: 추상적인 조언("콘텐츠 품질을 높이세요") 대신, 바로 복사해서 적용할 수 있는 **수정 전/후 문장, 코드 스니펫, 우선순위 액션 리스트**를 제공한다.

---

## 작업 모드 선택 (라우팅)

사용자 요청에 따라 아래 4개 모드 중 하나 이상을 선택해 실행한다.

### 모드 1: 블로그·콘텐츠 GEO 진단 및 리라이팅 (`geo-blog`)
- **대상**: 네이버 블로그, 티스토리, 워드프레스, 브런치, 자사몰 콘텐츠 초안 또는 발행 글
- **필수 참조**: `references/blog-geo-guide.md`
- **실행 절차**:
  1. 글의 핵심 타겟 질문(사용자가 검색창이나 AI에 실제로 치는 질문 1~3개)을 먼저 정의한다.
  2. `references/blog-geo-guide.md` 체크리스트로 현재 글을 진단한다 (첫 문단 직답 여부, H2/H3 질문형 구조, 비교표·요약·FAQ 유무, 1차 경험·수치 근거, 저품질 위험 요소).
  3. **즉시 적용 가능한 개선본**을 제시한다:
     - 추천 제목 3안 (검색 의도 일치 + 클릭 유도, 낚시성 배제)
     - 도입부 직답 요약 블록 (40~80자 핵심 답변)
     - 구조화된 본문 목차 및 비교표/FAQ 초안
     - 누락된 1차 경험 포인트 (사용자가 채워 넣을 자리 표시 `[직접 경험 입력]`)

### 모드 2: 웹사이트 종합 GEO 감사 (`geo-audit`)
- **대상**: 프로젝트 소스코드(HTML/Next.js/React/PHP/WordPress 등) 또는 공개 URL
- **필수 참조**: `references/scoring-rubric.md`, `references/technical-korea.md`
- **실행 절차**:
  1. 대상 페이지의 HTML 구조, `<title>`/`<meta>`/OG 태그, `robots.txt`, `sitemap.xml`, `llms.txt`, JSON-LD 스키마, 본문 텍스트(SSR 여부)를 확인한다.
  2. `references/scoring-rubric.md` 기준에 따라 **6개 영역 100점 만점**으로 채점한다.
  3. 결과를 아래 형식으로 출력한다:
     - **총점 및 영역별 점수표** (0~100점)
     - **치명적 이슈 (Critical)** — 수집 차단, 빈 HTML(CSR 전용), 메타 누락 등
     - **빠른 개선 Top 5 (Quick Wins)** — 30분 내 수정 가능하고 효과가 큰 항목
     - **항목별 수정 코드 스니펫**

### 모드 3: AI 크롤러 & `llms.txt` 설정 (`geo-crawlers`)
- **대상**: `robots.txt`, `llms.txt`, 메타 로봇 태그(`noindex`, `nosnippet`)
- **필수 참조**: `references/technical-korea.md`
- **실행 절차**:
  1. 사용자의 정책을 먼저 확인한다: "AI 검색 노출(인용)을 원하나요, 아니면 AI 학습 수집은 막고 검색 인용만 허용할까요?"
  2. 정책에 맞춰 `Yeti`(네이버), `Googlebot`, `OAI-SearchBot`(ChatGPT 검색), `GPTBot`(학습), `PerplexityBot`, `ClaudeBot` 규칙이 분리된 `robots.txt`를 생성한다.
  3. 사이트의 핵심 페이지와 서비스 설명을 AI가 빠르게 파악할 수 있도록 표준 `llms.txt` 초안을 작성한다.

### 모드 4: 한국어 JSON-LD 구조화 데이터 생성 (`geo-schema`)
- **대상**: 홈페이지, 블로그 글, FAQ, 상품/서비스 페이지, 지역 매장
- **필수 참조**: `references/technical-korea.md`
- **실행 절차**:
  1. 페이지 성격에 맞는 Schema.org 타입(`Organization`, `WebSite`, `Article`/`BlogPosting`, `FAQPage`, `Product`, `LocalBusiness`)을 선택한다.
  2. 페이지에 **실제로 보이는 텍스트와 100% 일치하는 값**만 JSON-LD에 넣는다 (보이지 않는 내용이나 가짜 리뷰 별점은 절대 넣지 않는다).
  3. 복사해 `<head>`에 바로 붙여 넣을 수 있는 `<script type="application/ld+json">` 코드와 검증 방법(Google Rich Results Test, 네이버 서치어드바이저)을 안내한다.

---

## 출력 포맷 규칙

- 한국어로 간결하고 명확하게 작성한다.
- 확인하지 못한 항목은 추측으로 점수를 주지 말고 `미확인(데이터 필요)`으로 표시한다.
- 개선안은 항상 **높은 영향 / 낮은 난이도** 순서로 정렬한다.
