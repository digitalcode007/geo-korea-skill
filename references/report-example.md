# 진단 보고서 예시 (모드 2: 웹사이트 종합 GEO 감사)

가상의 사이트 `example.com`의 서비스 소개 페이지 하나를 진단한 예시다. 실제 보고서는 이 순서와 표 모양을 따른다. 점수는 설명용으로 지어낸 값이다.

---

## 원인 판정: ① 수집 문제 — 크롤러가 본문을 못 읽음

- **G4 초기 HTML 실패**: `curl -s https://example.com/services/web` 결과가 빈 `<div id="root"></div>`뿐이고 본문 문장이 없음 (React CSR).
- G1·G2·G3·G5는 통과.
- 인용 근거 축은 **30/45 (67%)** 로 기준(60%)을 넘음. 단, 소스 코드 기준 점수이며 크롤러에게는 지금 이 본문이 보이지 않음.
- **먼저 고칠 곳**: 본문을 초기 HTML에 넣는 것(SSR·프리렌더링). 글 보강은 그다음.

## 점수

**총점 64 (확인 98/100점 기준) · C등급** — 로딩 성능 2점 미확인

### 사이트 공통 — 19/27

| 항목 | 점수 | 근거 |
|---|---:|---|
| Yeti 접근성 | 5/5 | robots.txt에서 허용 |
| AI 검색 크롤러 제어 | 5/5 | 검색용 봇은 `*` 묶음을 따름, `GPTBot`만 의도적으로 차단 |
| sitemap·lastmod | 2/4 | 모든 URL의 `lastmod`가 같은 날짜 |
| llms.txt | 0/3 | `/llms.txt` 없음 |
| 엔티티 일관성 | 4/5 | 소개 페이지만 옛 서비스명 사용 |
| 신뢰 페이지·공식 채널 | 3/5 | 연락처·방침은 있음, `sameAs` 없음 |

### 페이지별: `/services/web` — 44/71 (미확인 2점)

| 영역 | 점수 | 깎인 곳 |
|---|---:|---|
| 1. AI 인용성 | 17/25 | 첫 문단이 회사 소개로 시작, 가격 범위 없음 |
| 2. E-E-A-T | 13/20 | 실제 제작 사례 없음, 수정일 표시 없음 |
| 3. 한국 검색 (페이지 항목) | 6/15 | 초기 HTML 0/6, OG 이미지 없음 |
| 4. 기술 (페이지 항목) | 1/1 | 로딩 성능 미확인 |
| 5. 구조화 데이터 | 7/10 | `Service` 스키마에 가격 누락 |

> 로딩 성능은 측정 결과가 있어야 채점합니다. [PageSpeed Insights](https://pagespeed.web.dev/)에 URL을 넣고 모바일 성능 점수를 알려 주세요.

## Critical

1. **본문이 초기 HTML에 없음 (G4)** — 자바스크립트를 실행하지 않는 봇은 본문을 아예 못 보고, 실행하는 봇도 렌더링을 미뤄 반영이 늦어질 수 있음.
   보완: [Google: 자바스크립트 SEO 기본사항](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics?hl=ko)

## Quick Wins Top 5

| 순서 | 할 일 | 보완 링크 |
|---:|---|---|
| 1 | 서비스 페이지를 SSR 또는 프리렌더링으로 바꾸기 | [자바스크립트 SEO 기본사항](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics?hl=ko) |
| 2 | 첫 문단을 「무엇을, 얼마에, 며칠 만에」 직답으로 바꾸기 | [유용하고 신뢰할 수 있는 콘텐츠 만들기](https://developers.google.com/search/docs/fundamentals/creating-helpful-content?hl=ko) |
| 3 | `/llms.txt` 추가 | [llms.txt 제안 문서](https://llmstxt.org/) |
| 4 | sitemap `lastmod`를 실제 수정일로 | [사이트맵 만들기](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap?hl=ko) |
| 5 | `Organization` 스키마에 `sameAs` 추가 | [조직 구조화 데이터](https://developers.google.com/search/docs/appearance/structured-data/organization?hl=ko) |

## 항목별 수정 코드

(감점 항목마다 수정 전/후 코드나 문장을 붙인다. `technical-korea.md` 템플릿을 참고한다.)
