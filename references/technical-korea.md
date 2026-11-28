# 한국 환경 기술 GEO 레퍼런스 (`robots.txt` · `llms.txt` · JSON-LD)

네이버 서치어드바이저, Google Search Central, OpenAI/Anthropic/Perplexity 공식 크롤러 문서를 기준으로 정리한 기술 템플릿이다.

---

## 1. 주요 검색·AI 크롤러 User-Agent 정리

| 크롤러 (User-Agent) | 운영사 | 역할 | 권장 정책 (검색 노출 희망 시) |
|---|---|---|---|
| `Yeti` | 네이버 | 네이버 웹문서·AI 검색 수집 | **Allow (필수)** |
| `Googlebot` | 구글 | 구글 검색·AI 오버뷰 색인 | **Allow (필수)** |
| `OAI-SearchBot` | OpenAI | ChatGPT 실시간 웹 검색·출처 인용 | **Allow (권장)** |
| `PerplexityBot` | Perplexity | Perplexity 검색·인용 | **Allow (권장)** |
| `Claude-SearchBot` | Anthropic | Claude 웹 검색·인용 | **Allow (권장)** |
| `GPTBot` | OpenAI | AI 모델 학습용 데이터 수집 | 선택 (학습 거부 시 Disallow) |
| `ClaudeBot` | Anthropic | AI 모델 학습용 데이터 수집 | 선택 (학습 거부 시 Disallow) |
| `Google-Extended` | 구글 | Gemini 모델 학습 제어 토큰 | 선택 (학습 거부 시 Disallow) |
| `ChatGPT-User` | OpenAI | ChatGPT 사용자가 물을 때 그 페이지를 가져옴 | robots.txt 가 적용되지 않을 수 있음 |
| `Perplexity-User` | Perplexity | Perplexity 사용자 질문 때 페이지를 가져옴 | robots.txt 를 대체로 따르지 않음 |
| `Claude-User` | Anthropic | Claude 사용자 질문 때 페이지를 가져옴 | robots.txt 를 따름 |

- `*-User` 봇은 자동 수집이 아니라 **사람이 시켜서 오는 요청**이라, 운영사에 따라 robots.txt 로 완전히 막을 수 없다. 꼭 숨길 경로는 robots.txt 가 아니라 로그인·서버 차단으로 막는다.
- 위 표의 `*-User` 동작은 각 사 공식 문서(OpenAI·Perplexity·Anthropic 크롤러 안내) 기준이며, 확인한 날은 2026-11-28 이다. 바뀔 수 있으니 적용 전에 다시 확인한다.

### 템플릿 A: 검색·AI 인용 전면 허용 (일반 블로그·비즈니스 사이트 권장)
```text
User-agent: *
Allow: /
Disallow: /admin/
Disallow: /api/

Sitemap: https://example.com/sitemap.xml
```
- `Yeti`·`Googlebot`·`OAI-SearchBot`·`PerplexityBot`·`Claude-SearchBot` 등 검색·인용 봇은 `User-agent: *` 묶음을 그대로 따르므로 따로 적지 않아도 된다.

### 템플릿 B: AI 검색 인용은 허용하되, 모델 학습 수집만 차단
```text
User-agent: *
Allow: /
Disallow: /admin/
Disallow: /api/

# 모델 학습 전용 크롤러 차단 (검색·인용 봇은 위 * 묶음을 따른다)
User-agent: GPTBot
User-agent: ClaudeBot
User-agent: Google-Extended
Disallow: /

Sitemap: https://example.com/sitemap.xml
```

> **주의 — 묶음(group) 규칙**: 크롤러는 자기 이름과 가장 구체적으로 맞는 묶음 **하나만** 따르고, 나머지 묶음은 무시한다(RFC 9309). 예를 들어 `User-agent: Yeti` / `Allow: /` 묶음을 따로 만들면 Yeti 는 `User-agent: *` 의 `Disallow: /admin/` 을 물려받지 않아 관리자 경로가 열린다. 특정 봇 묶음을 만들 때는 막아야 할 경로(`Disallow`)를 그 묶음에도 다시 적는다.

---

## 2. `llms.txt` 표준 템플릿

사이트 루트(`/llms.txt`)에 배치해 AI 에이전트가 사이트의 핵심 구조와 대표 문서를 빠르게 파악하도록 돕는다. (검색 순위 보장 파일은 아니며, 에이전트 탐색 편의용 표준 제안이다.)

```markdown
# 사이트/브랜드명

> 한 문장으로 이 사이트가 무엇을 하는 곳인지, 누구를 위한 서비스인지 명확히 적습니다.

## 핵심 페이지
- [서비스 소개](https://example.com/about): 주요 기능과 대상 고객 요약
- [가격 안내](https://example.com/pricing): 플랜별 제공 범위와 요금
- [자주 묻는 질문](https://example.com/faq): 도입·이용 관련 핵심 Q&A

## 대표 가이드 / 콘텐츠
- [가이드 제목 1](https://example.com/blog/guide-1): 핵심 요약 한 줄
- [가이드 제목 2](https://example.com/blog/guide-2): 핵심 요약 한 줄

## 공식 채널 및 문의
- 문의: contact@example.com
- GitHub: https://github.com/example
```

---

## 3. 한국어 JSON-LD 구조화 데이터 템플릿

> **주의**: JSON-LD에 넣는 모든 값은 실제 웹페이지 화면에 보이는 내용과 일치해야 한다.

### (1) 홈/브랜드 (`Organization` + `WebSite`)
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "브랜드명",
  "url": "https://example.com",
  "logo": "https://example.com/logo.png",
  "description": "브랜드 핵심 설명 한 문장",
  "sameAs": [
    "https://blog.naver.com/example",
    "https://github.com/example"
  ]
}
</script>
```

### (2) 블로그/가이드 글 (`Article`)
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "글 제목 (화면 H1과 동일)",
  "description": "글 핵심 요약 1~2문장",
  "author": {
    "@type": "Person",
    "name": "작성자명"
  },
  "datePublished": "2026-11-28",
  "dateModified": "2026-11-28",
  "inLanguage": "ko-KR",
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://example.com/blog/post-slug"
  }
}
</script>
```

### (3) 자주 묻는 질문 (`FAQPage`)

> 구글 FAQ 리치 결과는 2023년 8월부터 정부·보건 분야의 권위 있는 사이트에만 표시된다. 일반 사이트에서 이 스키마는 화면의 Q&A 구조를 기계가 읽기 쉽게 알려 주는 용도이며, Rich Results Test 는 구문 오류 확인용으로만 쓴다.

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "질문 1을 그대로 적습니다.",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "질문 1에 대한 명확한 답변을 적습니다."
      }
    },
    {
      "@type": "Question",
      "name": "질문 2를 그대로 적습니다.",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "질문 2에 대한 명확한 답변을 적습니다."
      }
    }
  ]
}
</script>
```

---

## 4. 배포 후 필수 검증 체크리스트

1. **초기 HTML 확인**: `curl -s https://example.com | head -n 100` 했을 때 핵심 제목과 본문이 HTML에 그대로 들어있는지 확인 (CSR 전용 빈 `<div>` 주의)
2. **메타·OG 확인**: `<title>`, `meta[name="description"]`, `og:title`, `og:description`, `og:image`, `canonical` 중복/누락 확인
3. **네이버 서치어드바이저**: 사이트 소유 확인 → `sitemap.xml` / RSS 제출 → 웹페이지 최적화 진단 확인
4. **구글 리치 결과 테스트**: JSON-LD 구문 오류 및 경고 0건 확인
