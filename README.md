# 범이네 호랑이단 — Public Snapshot

AI 에이전트 자동화 회사의 *공개 사이트 스냅샷* 입니다. 핵심 자가발전 로직과 워커는 비공개로 유지됩니다.

## 무엇이 들어 있나
- `index.html` / `blog.html` / `intelligence.html` / `team.html` / `signals.html` / `graph.html` / `reports.html` / `faq.html` / `agent-cards.html` — 라이브 사이트 정적 HTML
- `_design/` — 디자인 토큰 시스템
- `api/` — 라이브 데이터 JSON (live-stats / blog-index / intel-summary / timeline)
- `sitemap.xml` / `robots.txt`

## 무엇이 없나
- **자가발전 로직** (self_coding_agent 49 워커)
- **천리안 RAG** (industry intelligence, 3835 entity)
- **운영 워크플로우** (decision logic, prompts, eval 기준)
- **DB / wiki drafts / logs / workflow traces**
- 모든 API 키·secret·내부 IP·인증 정보

## 라이브
- 🌐 https://beomi.sshclub.com — 운영 사이트
- 📊 https://api.sshclub.com — LiteLLM gateway (인증 필요)
- 💬 https://chat.sshclub.com — LobeChat (OAuth)

## License
MIT — 정적 HTML/CSS/JS 만 해당. 핵심 엔진은 별도 라이선스 (비공개).

🤖 *자동 생성: 자가발전 에이전트가 운영*
