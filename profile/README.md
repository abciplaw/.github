<p align="center">
  <a href="https://abcip.co.kr/?utm_source=github&utm_medium=org_profile&utm_campaign=abciplaw"><img src="https://github.com/abciplaw/startup-ip-skills/raw/main/assets/abcip-logo.png" alt="ABC특허법률사무소 · ABC IP LAW" width="420"></a>
</p>

<p align="center">
  <strong>한국 특허·상표 사무소 · AI 에이전트로 쓰는 오픈소스 지식재산 스킬과 공식 원전 MCP를 공개합니다</strong><br>
  <a href="https://abcip.co.kr/?utm_source=github&utm_medium=org_profile&utm_campaign=abciplaw">abcip.co.kr</a> · <a href="https://abcip.co.kr/ai-connector?utm_source=github&utm_medium=org_profile&utm_campaign=abciplaw">AI 커넥터 (MCP)</a> · <a href="mailto:abcip@abcip.co.kr">abcip@abcip.co.kr</a>
</p>

---

**ABC특허법률사무소(ABC IP LAW)** 는 AI·소프트웨어·반도체 장비 등 딥테크 분야에서 특허·상표 출원과 기업 IP 포트폴리오(외부 CIPO·FTO)를 함께해 온 한국 변리사 사무소입니다.

개발팀과 IP 실무자가 이미 AI 에이전트(Claude Code, Codex, Gemini CLI, Antigravity)로 일하고 있다면, 특허 후보 발굴·선행상표 검색 준비·지식재산처 공식 심사기준 조회까지 에이전트 워크플로 안에서 안전하게 돌릴 수 있도록 오픈소스 IP 툴킷을 공개합니다.

## ABC IP LAW 오픈소스 IP 툴킷 & 원격 커넥터

목적에 맞는 저장소 또는 커넥터를 선택하세요.

| 대상 | 저장소 / 서비스 | 핵심 기능 | 보안·운영 방식 |
|---|---|---|---|
| **스타트업·개발팀** | **[abciplaw/startup-ip-skills](https://github.com/abciplaw/startup-ip-skills)** | 코드베이스·R&D/IR 자료 특허 포트폴리오 발굴(`/abciplaw:patent-portfolio`, `v0.7.0`) + 선행상표 검색·키프리스 검색식(`/abciplaw:trademark-search`) | **실행 코드 0 · 네트워크 0** (Markdown/JSON 전용 · CI 자동검증) |
| **변리사·IP팀·개발자** | **[abciplaw/kipo-guides-mcp](https://github.com/abciplaw/kipo-guides-mcp)** | 지식재산처(MOIP, 구 특허청 KIPO)·국가법령정보센터·특허심판원·문화체육관광부/한국저작권위원회 6대 영역 **58종 공식 심사기준·징수규칙·특허법 시행규칙/서식·로카르노·니스·생성형 AI 저작권 상담사례집/안내서** 로컬 MCP 서버 & CLI (`v1.3.0`) | **공공누리 준수** (원문 미재배포 · 사용자 로컬 빌드 · 런타임 stdlib 전용) |
| **IP 실무자·연구자** | **[abciplaw/korean-ip-skills](https://github.com/abciplaw/korean-ip-skills)** | 근거 검증(`source-verification`) · 수정 범위 통제(`change-control`) 검수 완료 스킬 + 한국 특허 실무 설계 초안 아카이브 | Reviewed 2종 배포 · Draft 7종 `drafts/` 분리 |
| **Claude·ChatGPT·Codex 사용자** | **[abcip.co.kr AI 커넥터 (원격 MCP)](https://abcip.co.kr/ai-connector?utm_source=github&utm_medium=org_profile&utm_campaign=abciplaw)** | 설치 없이 `https://abcip.co.kr/mcp` 연결로 관납료·법정기한 계산, 실무 규정 해설집 9편 조회 및 변리사 상담 접수 | Streamable HTTP · 로그인 없음 · 공식 MCP Registry 등재(`kr.co.abcip/consultation`) |

---

## 가장 먼저 써보기: 스타트업 특허 발굴 & 선행상표 검색

Claude Code에서 세 줄이면 설치 없이 보안 보증(실행 코드 0줄) 그대로 시작할 수 있습니다.

```text
/plugin marketplace add abciplaw/startup-ip-skills
/plugin install abciplaw@startup-ip-skills
/abciplaw:patent-portfolio
```

- **설치 없이 쓰기**: 단일 파일판 [PROMPT.md](https://github.com/abciplaw/startup-ip-skills/blob/main/abciplaw/PROMPT.md) · [PROMPT-trademark-search.md](https://github.com/abciplaw/startup-ip-skills/blob/main/abciplaw/PROMPT-trademark-search.md)
- **가상 결과 예시**: [세정장비 약액관리 포트폴리오 요약 보기](https://github.com/abciplaw/startup-ip-skills/blob/main/examples/patent-portfolio/%EA%B0%80%EC%83%81%EC%98%88%EC%8B%9C_%EC%84%B8%EC%A0%95%EC%9E%A5%EB%B9%84%EC%95%BD%EC%95%A1%EA%B4%80%EB%A6%AC/patent-portfolio/00_%ED%8F%AC%ED%8A%B8%ED%8F%B4%EB%A6%AC%EC%98%A4%EC%9A%94%EC%95%BD.md)
- **Codex · Gemini CLI · Antigravity 설치 안내**: [abciplaw/README.md](https://github.com/abciplaw/startup-ip-skills/blob/main/abciplaw/README.md)

## 공식 원전 58종 조회: KIPO Guides MCP (`v1.3.0`)

사설 블로그나 불확실한 기억 대신, 지식재산처(MOIP)·국가법령정보센터·특허심판원 및 문화체육관광부·한국저작권위원회의 **6대 IP 영역(특허 20 · 디자인 11 · 상표 12 · 공통·수수료 9 · 심판 1 · 생성형 AI 저작권 5)** 공식 원전을 출처(조항·사례번호·기준쪽·PDF 페이지)와 함께 조회합니다.

```bash
git clone https://github.com/abciplaw/kipo-guides-mcp.git
cd kipo-guides-mcp && pip install pymupdf olefile
python -B kipo_guides.py download && python -B kipo_guides.py build
```

---

## 신규성 보호 정책 & 검토 의뢰

- **공개 Issues·PR 제한 이유**: 출원 전 발명이나 스킬 결과물을 공개 GitHub 게시판(이슈·PR)에 올리면 공지로 간주되어 **국내·해외 특허 신규성을 상실할 위험**이 있습니다. 이용자 보호를 위해 모든 공개 저장소의 Issues·PR 작성을 제한하며, 문의·버그 제보·상담은 비공개 채널로만 받습니다.
- **비공개 메일 문의**: `abcip@abcip.co.kr` *(스킬 결과 검토 문의 시 메일 제목에 `[GH-특허]` 또는 `[GH-상표]`를 적어 주시면 빠르게 안내드립니다)*
- **원격 AI 커넥터**: `https://abcip.co.kr/mcp` ([연결 안내](https://abcip.co.kr/ai-connector?utm_source=github&utm_medium=org_profile&utm_campaign=abciplaw) · [llms.txt](https://abcip.co.kr/llms.txt))
- **전화**: 070-7610-8750 · **홈페이지**: [abcip.co.kr](https://abcip.co.kr/?utm_source=github&utm_medium=org_profile&utm_campaign=abciplaw)

---

**ABC IP LAW** is a Korean patent and trademark firm working with deep-tech companies in AI, software, and semiconductor equipment. We publish open AI-agent tools for Korean IP:

- **[abciplaw/startup-ip-skills](https://github.com/abciplaw/startup-ip-skills)** — Zero-code, zero-network Patent Portfolio Discovery and Korean Trademark Pre-filing Search skills for engineering teams and founders.
- **[abciplaw/kipo-guides-mcp](https://github.com/abciplaw/kipo-guides-mcp)** — Open-source local builder, CLI, and stdio MCP server for 58 official Korean IP & generative AI copyright guides across 6 domains by MOIP (formerly KIPO), `law.go.kr`, IPTAB, and MCST/KCC (KOGL-compliant, no redistributed PDFs).
- **[abciplaw/korean-ip-skills](https://github.com/abciplaw/korean-ip-skills)** — Auditable safety/verification skills (`change-control`, `source-verification`) and isolated draft workflows.
- **Remote AI Connector**: `https://abcip.co.kr/mcp` ([Guide](https://abcip.co.kr/ai-connector?utm_source=github&utm_medium=org_profile&utm_campaign=abciplaw)) · Private inquiries (public issues restricted to protect patent novelty): `abcip@abcip.co.kr`

<sub>이 계정의 내용은 법률 자문이 아닙니다. Nothing here is legal advice. Repositories are licensed under Apache 2.0; the firm's names and logo are not.</sub>
