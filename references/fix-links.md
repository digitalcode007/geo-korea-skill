# 보완 링크 모음 (Fix Links)

감점된 항목마다 고치는 방법이 담긴 공식 문서 링크를 하나씩 붙일 때 이 표에서 고른다. **여기 없는 주소는 지어내지 않는다.** 주소가 바뀌면 이 파일만 고친다.

---

## 수집 관문 (G1~G5)

| 관문 | 링크 | 볼 곳 |
|---|---|---|
| G1 응답 | [Google: HTTP 상태 코드와 네트워크 오류](https://developers.google.com/search/docs/crawling-indexing/http-network-errors?hl=ko) | 4xx·5xx·리디렉션이 수집에 주는 영향 |
| G2 robots.txt | [네이버 서치어드바이저: robots.txt 설정하기](https://searchadvisor.naver.com/guide/seo-basic-robots) | Yeti 허용 설정 |
| G2 robots.txt | [Google: robots.txt 소개](https://developers.google.com/search/docs/crawling-indexing/robots/intro?hl=ko) | 묶음(그룹) 규칙, 차단 범위 |
| G2 AI 봇 이름 | [OpenAI 크롤러](https://developers.openai.com/api/docs/bots) · [Perplexity 크롤러](https://docs.perplexity.ai/docs/resources/perplexity-crawlers) · [Anthropic 크롤러](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) | 검색용·학습용·사용자 요청용 봇 구분 |
| G3 메타 로봇 | [Google: noindex로 색인 차단](https://developers.google.com/search/docs/crawling-indexing/block-indexing?hl=ko) · [Google: 로봇 메타 태그·X-Robots-Tag](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag?hl=ko) | `noindex`·`nosnippet` 제거 |
| G4 초기 HTML | [Google: 자바스크립트 SEO 기본사항](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics?hl=ko) | SSR·프리렌더링으로 본문을 초기 HTML에 넣기 |
| G5 접근 차단 | [Google: 페이월 콘텐츠 구조화 데이터](https://developers.google.com/search/docs/appearance/structured-data/paywalled-content?hl=ko) | 유료·로그인 콘텐츠를 검색에 알리는 법 |

## 1~2영역: 인용 근거 (인용성·E-E-A-T)

| 항목 | 링크 | 볼 곳 |
|---|---|---|
| 직답·독립 문단·수치·1차 경험 | [Google: 유용하고 신뢰할 수 있는 콘텐츠 만들기](https://developers.google.com/search/docs/fundamentals/creating-helpful-content?hl=ko) | 자가 진단 질문, 경험·전문성 |
| AI 검색 노출 전반 | [Google: AI 기능과 웹사이트](https://developers.google.com/search/docs/appearance/ai-features?hl=ko) | AI 개요에 쓰이는 조건 |
| 네이버 검색 기본 | [네이버 서치어드바이저: 검색엔진 최적화의 목적](https://searchadvisor.naver.com/guide/seo-basic-intro) | 네이버가 보는 문서 품질 |
| 작성자·작성일 | [Google: 기사(Article) 구조화 데이터](https://developers.google.com/search/docs/appearance/structured-data/article?hl=ko) | `author`·`datePublished`·`dateModified` |

## 3영역: 한국 검색·메타

| 항목 | 링크 | 볼 곳 |
|---|---|---|
| `<title>` | [Google: 제목 링크](https://developers.google.com/search/docs/appearance/title-link?hl=ko) | 페이지별 고유 제목 |
| `meta description` | [Google: 스니펫](https://developers.google.com/search/docs/appearance/snippet?hl=ko) | 설명문 작성 기준 |
| OG 태그 | [The Open Graph protocol](https://ogp.me/) | `og:title`·`og:description`·`og:image` |

## 4영역: 기술 GEO

| 항목 | 링크 | 볼 곳 |
|---|---|---|
| `sitemap.xml`·`lastmod` | [Google: 사이트맵 만들기](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap?hl=ko) | 형식, `lastmod` 관리 |
| `llms.txt` | [llms.txt 제안 문서](https://llmstxt.org/) | 파일 형식 |
| 이미지 `alt` | [Google: 이미지 SEO](https://developers.google.com/search/docs/appearance/google-images?hl=ko) | 대체 텍스트 |
| 로딩 성능 측정 | [PageSpeed Insights](https://pagespeed.web.dev/) · [Lighthouse 안내](https://developer.chrome.com/docs/lighthouse/overview?hl=ko) | 공개 URL은 PageSpeed Insights, 개발 중이면 크롬 개발자 도구 Lighthouse |
| 로딩 성능 개선 | [web.dev: Core Web Vitals](https://web.dev/articles/vitals?hl=ko) | LCP·INP·CLS 개선 |

## 5~6영역: 구조화 데이터·브랜드

| 항목 | 링크 | 볼 곳 |
|---|---|---|
| JSON-LD 기본 | [Google: 구조화 데이터 소개](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data?hl=ko) | 형식과 일반 지침 |
| 문법 검사 | [리치 결과 테스트](https://search.google.com/test/rich-results) · [Schema.org 검사기](https://validator.schema.org/) | 오류·경고 확인 |
| `Organization`·`sameAs` | [Google: 조직 구조화 데이터](https://developers.google.com/search/docs/appearance/structured-data/organization?hl=ko) | 로고·공식 채널 연결 |
| 브랜드명 일관성 | [Google: 사이트 이름](https://developers.google.com/search/docs/appearance/site-names?hl=ko) | 사이트 이름 지정 |
