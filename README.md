# GEO Korea Skill (`geo-korea-skill`)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent_Skills-SKILL.md-10b981.svg)](#설치-방법)
[![Targets](https://img.shields.io/badge/Targets-Naver_%7C_Google_%7C_ChatGPT_%7C_Perplexity-6366f1.svg)](#무엇을-다루나요)

**한국 검색 환경(네이버 · 구글 AI 오버뷰 · ChatGPT · Perplexity)에 맞춘 오픈소스 GEO(Generative Engine Optimization) 에이전트 스킬**입니다.

해외에 공개된 MIT 오픈소스 GEO 스킬들의 표준 프레임워크(인용성 점수, AI 크롤러 접근성, 구조화 데이터, E-E-A-T)를 취합하고, 국내에서 실제 수요가 가장 큰 **네이버 검색(Yeti · AI 브리핑) + 블로그(네이버 블로그 · 티스토리 · 워드프레스) 콘텐츠 최적화**까지 함께 다룰 수 있도록 개량했습니다.

Claude Code, Cursor, Antigravity, Codex 등 `SKILL.md`를 읽을 수 있는 모든 AI 코딩·글쓰기 에이전트에서 바로 사용할 수 있습니다.

---

## 왜 만들었나요?

해외 인기 GEO 스킬들은 대부분 영어권 SaaS·구글 기준이라 국내 실무에 바로 쓰기 아쉬운 점이 많았습니다.

- 네이버 크롤러(`Yeti`)와 네이버 서치어드바이저·AI 브리핑 대응이 빠져 있음
- 개발자용 기술 점검(`JSON-LD`, `llms.txt`) 위주라 **블로거·마케터·1인 사업자**가 바로 쓸 수 있는 글쓰기·리라이팅 기준이 부족함
- 한국어 질문 패턴과 요약 인용 구조에 맞는 체크리스트가 없음

이 스킬은 **블로그·콘텐츠 GEO**와 **웹사이트 기술 GEO** 두 트랙을 하나로 묶어 누구나 바로 실행할 수 있게 정리했습니다.

---

## 무엇을 다루나요?

| 모드 | 대상 | 하는 일 |
|---|---|---|
| **블로그·콘텐츠 GEO** | 블로거 · 마케터 · 1인 사업자 | 작성 중인 글이나 발행된 블로그 글을 AI 검색(네이버 AI 브리핑 · 구글 AI 오버뷰 · ChatGPT · Perplexity)이 인용하기 좋은 구조로 진단하고 리라이팅 |
| **웹사이트 종합 GEO 감사** | 개발자 · 바이브코더 · 자사몰 | 점수가 낮은 원인이 「크롤러가 못 읽음」인지 「읽었지만 인용할 근거가 적음」인지 먼저 판정하고, 6개 영역(100점 만점)으로 채점해 보완 링크와 함께 우선순위 개선안 생성 |
| **AI 크롤러 & `llms.txt` 점검** | 개발자 · 사이트 운영자 | `robots.txt`(Yeti, Googlebot, GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot) 및 `llms.txt` 구성 점검·생성 |
| **구조화 데이터(JSON-LD) 생성** | 개발자 · 워드프레스/자사몰 운영자 | `Organization`, `WebSite`, `Article`, `FAQPage`, `Product` 한국어 JSON-LD 템플릿 생성 |

---

## 설치 방법

### 1. Claude Code
```bash
git clone https://github.com/digitalcode007/geo-korea-skill.git ~/.claude/skills/geo-korea
```
또는 프로젝트 단위:
```bash
git clone https://github.com/digitalcode007/geo-korea-skill.git .claude/skills/geo-korea
```

### 2. Cursor / Windsurf / Codex
레포를 클론한 뒤 `.cursor/skills/geo-korea/` 또는 에이전트 스킬 폴더에 넣거나, 프롬프트에서 `SKILL.md`를 참조(@멘션)하세요.

### 3. Antigravity
```bash
git clone https://github.com/digitalcode007/geo-korea-skill.git ~/.gemini/config/skills/geo-korea
```

---

## 사용 예시

설치 후 AI 에이전트에게 자연어로 요청하면 됩니다.

```text
# 1. 블로그 글 GEO 리라이팅
"이 블로그 초안을 네이버 AI 브리핑이랑 ChatGPT가 인용하기 좋은 구조로 GEO 진단하고 다듬어줘."

# 2. 내 사이트 종합 감사 (0~100점)
"이 프로젝트 코드(또는 URL)를 GEO 기준으로 100점 만점 채점하고, 지금 당장 고칠 것 Top 5 뽑아줘."

# 3. 한국 검색 + AI 봇용 robots.txt / llms.txt 생성
"네이버 Yeti랑 GPTBot, PerplexityBot 대응하는 robots.txt랑 llms.txt 만들어줘."

# 4. JSON-LD 스키마 생성
"이 랜딩페이지에 맞는 Organization + FAQPage JSON-LD 스키마 만들어줘."
```

---

## 100점 채점 모델 요약

| 영역 | 배점 | 핵심 확인 항목 |
|---|---:|---|
| AI 인용성 (Citability) | 25점 | 첫 문단 직답(Answer-First), 독립 인용 가능한 문단, 수치·비교표·FAQ |
| 콘텐츠 E-E-A-T | 20점 | 실제 1차 경험·근거, 출처 명시, 저자/작성일·수정일 투명성 |
| 한국 검색·네이버 대응 | 20점 | `Yeti` 허용, SSR/초기 HTML 텍스트, 메타·OG 태그, 한국어 의도 일치 |
| 기술 GEO (Technical) | 15점 | AI 크롤러(`OAI-SearchBot`, `PerplexityBot` 등) 접근성, 모바일·속도(PageSpeed Insights·Lighthouse 결과로 채점), `llms.txt` |
| 구조화 데이터 (Schema) | 10점 | JSON-LD 유효성(`Organization`, `Article`, `FAQPage`, `Product`) |
| 브랜드·신뢰 신호 | 10점 | 공식 채널(`sameAs`), 일관된 브랜드·엔티티 표기, 연락처·정책 페이지 |

점수보다 먼저 **원인 판정**을 보여 줍니다.

- **① 수집 문제**: 응답 코드, robots.txt, `noindex`, 초기 HTML, 로그인·차단 화면 다섯 관문 중 하나라도 막혀 크롤러가 못 읽는 경우
- **② 근거 부족**: 다 읽히지만 인용성·E-E-A-T 점수가 60% 미만인 경우

확인하지 못한 항목은 0점이 아니라 분모에서 빼고, 사이트 공통 항목과 페이지별 항목을 나눠 채점합니다. 상세 기준은 [`references/scoring-rubric.md`](references/scoring-rubric.md), 결과 모양은 [`references/report-example.md`](references/report-example.md)를 참고하세요.

---

## 폴더 구조

```text
geo-korea-skill/
├── README.md                    # 사용 안내 및 설치 방법
├── SKILL.md                     # 에이전트 메인 스킬 지침
├── LICENSE                      # MIT License
├── NOTICE                       # 참고한 MIT 프로젝트 저작권 표기
└── references/
    ├── scoring-rubric.md        # 원인 판정 + 0~100점 6개 영역 채점표
    ├── report-example.md        # 진단 보고서 예시
    ├── fix-links.md             # 감점 항목별 공식 보완 문서 링크
    ├── blog-geo-guide.md        # 블로그(네이버·티스토리·워드프레스) GEO 글쓰기 가이드
    └── technical-korea.md       # 한국 검색 + AI 크롤러 robots.txt / llms.txt / JSON-LD 템플릿
```

---

## 업데이트 내역

이미 설치했다면 스킬 폴더에서 `git pull` 한 번으로 최신 판을 받을 수 있습니다.

### 2026-11-29
- 점수가 낮을 때 원인을 먼저 판정합니다: **① 수집 문제**(크롤러가 못 읽음) / **② 근거 부족**(읽었지만 인용할 근거가 적음)
- 확인하지 못한 항목은 0점이 아니라 분모에서 빼고, 사이트 공통 항목과 페이지별 항목을 나눠 채점합니다
- 로딩 성능은 PageSpeed Insights·Lighthouse 결과로만 채점하고, 감점 항목마다 공식 보완 문서 링크를 붙입니다 ([`fix-links.md`](references/fix-links.md), [`report-example.md`](references/report-example.md) 추가)

### 2026-11-28
- 최초 공개
- `robots.txt` 템플릿의 봇 묶음 규칙을 바로잡고, FAQ 리치 결과 설명을 현재 구글 기준으로 고쳤습니다
- 사용자 요청용 봇(`ChatGPT-User`, `Claude-User`, `Perplexity-User`)을 추가하고, 근거 없는 수치를 정리했으며, 참고 프로젝트 저작권 표기([`NOTICE`](NOTICE))를 추가했습니다

---

## 참고 및 출처 (Open Source & Public References)

본 스킬은 아래 공개 오픈소스(MIT) 프로젝트들의 평가 프레임워크와 공식 가이드라인을 참고하여 한국 환경에 맞게 재구성했습니다.

- Princeton KDD 2024 GEO 연구 프레임워크 (*GEO: Generative Engine Optimization*)
- [TheSmokeDev/geo-skills](https://github.com/TheSmokeDev/geo-skills) (MIT) — 6개 영역 가중치 채점 구조 참고
- [zubair-trabzada/geo-seo-claude](https://github.com/zubair-trabzada/geo-seo-claude) (MIT) — 종합 GEO 감사 워크플로우 참고
- [Auriti-Labs/geo-optimizer-skill](https://github.com/Auriti-Labs/geo-optimizer-skill) (MIT) — AI 크롤러·인용성 체크리스트 참고
- [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (MIT) — Google AI Optimization 정렬 기준 참고
- Google Search Central & 네이버 서치어드바이저 공식 공개 가이드라인

참고한 MIT 프로젝트의 저작권 표기는 [`NOTICE`](NOTICE)에 모아 두었습니다.

---

## 기여하기 (Contributing)

한국 검색 환경(네이버, 다음, 구글 코리아, AI 검색)에 도움이 되는 체크리스트 개선, 오탈자 수정, 플랫폼별 템플릿 PR을 환영합니다.
