<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8b5418,50:7c3a3e,100:681d5c&height=230&section=header&text=ChangGeun%20Park&fontSize=56&fontColor=ffffff&fontAlignY=38&desc=Backend%20%C2%B7%20AI%20Developer&descSize=22&descAlignY=61&animation=fadeIn" width="100%" alt="ChangGeun Park — Backend · AI Developer" />

<a href="https://github.com/chang0580">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=16&duration=3200&pause=1100&color=F59E0B&center=true&vCenter=true&width=720&height=34&lines=Backend+%C2%B7+AI+Developer+%7C+Chosun+Univ.+Intelligent+IoT;Building+AI+Agents+with+Spring+AI+(MCP)%2C+RAG+%26+Computer+Vision;Operating+Real+Services+with+Docker%2C+Nginx+Blue-Green+%26+Jetson+Orin" alt="Typing SVG" />
</a>

<br/>

**조선대학교 전자공학부 지능IoT 전공** · 문제를 직접 정의하고, 학습·백엔드·배포까지 끝까지 책임지는 개발자 **박창근**입니다.

<p>
  <a href="https://unqiuepcg.java21.net"><img src="https://img.shields.io/badge/Blogville-Live_Service-d97706?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Blogville Live" /></a>
  <a href="https://github.com/fashion-agent-team"><img src="https://img.shields.io/badge/Team-인당수의_밤-1e3a8a?style=for-the-badge&logo=github&logoColor=white" alt="Team 인당수의 밤" /></a>
  <a href="https://github.com/handsomeguen"><img src="https://img.shields.io/badge/Org-Blogville-1b1530?style=for-the-badge&logo=github&logoColor=white" alt="Org Blogville" /></a>
  <a href="mailto:ckdrms8989@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-681d5c?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<img src="https://komarev.com/ghpvc/?username=chang0580&style=flat-square&color=d97706&label=PROFILE+VIEWS" alt="Profile Views" />

</div>

---

## ⚡ Engineering Highlights

<table>
  <tr>
    <td width="25%" valign="top">
      <b>🧠 AI · Computer Vision</b><br/><br/>
      직접 모델 학습 <b>109시간+</b><br/>
      눈화장 ResNet18 <b>396판</b> 실험<br/>
      이미지 임베딩 <b>12종</b> 벤치마크
    </td>
    <td width="25%" valign="top">
      <b>🔌 Backend · MCP · RAG</b><br/><br/>
      Spring AI MCP 서버 <b>3개</b> 구현<br/>
      <code>pgvector</code> + <code>FashionSigLIP</code><br/>
      WCCN 보정 매칭 <b>36% → 78%</b>
    </td>
    <td width="25%" valign="top">
      <b>🚀 Production · DevOps</b><br/><br/>
      <b>Blogville</b> 실서비스 상시 운영<br/>
      Nginx <b>Blue-Green</b> 무중단 배포<br/>
      Jetson Orin 2대 Docker 분산
    </td>
    <td width="25%" valign="top">
      <b>📐 Engineering Culture</b><br/><br/>
      Spec-Kit 명세 기반 개발<br/>
      Git Flow · PR 리뷰 · CI 자동화<br/>
      Vitest · Playwright E2E · 80% CI
    </td>
  </tr>
</table>

---

## 🗂 Featured Projects Overview

| 프로젝트 | 한 줄 소개 | 핵심 역할 | 주요 기술 |
| --- | --- | --- | --- |
| [**👕 심청이 · 패션 에이전트**](https://github.com/fashion-agent-team) | 시각장애인을 위한 음성 AI 옷 코디 에이전트 *(팀 인당수의 밤 · 3인)* | `mcp-closet` · `mcp-face-check`(화장) · `mcp-weather` · 젯슨 2대 배포 | Java 21, Spring AI(MCP), pgvector, PyTorch, ONNX, Jetson |
| [**🏮 Blogville**](https://github.com/handsomeguen/blogville) | 2.5D 도트 마을과 캐릭터 성장을 결합한 블로그 플랫폼 · [Live](https://unqiuepcg.java21.net) · [Docs](https://github.com/handsomeguen/docs) | 기획 · 아키텍처 · Spec-Kit 명세 · Blue-Green 운영 *(AI 협업)* | Next.js 16, TypeScript, PostgreSQL 16, Drizzle, Docker, Nginx |
| [**🤖 Jetson Orin AI 실습**](https://github.com/AIP-1/embedding_gemma2-AIGJ_01_011) | 엣지 디바이스 멀티모달 임베딩 · 카메라 응용 · 센서 시계열 이상 탐지 | 엣지 AI 파이프라인 구현 및 실험 | Python, EmbeddingGemma, Jetson Orin Nano |
| [**🚆 KTX/SRT 취소표 감시 봇**](https://github.com/chang0580/ktx-srt-watcher) | GitHub Actions 스케줄러 기반 열차 취소표 자동 탐지 및 텔레그램 알림 | 자동화 크론 워크플로우 및 알림 봇 구성 | Python, GitHub Actions, Telegram Bot API |

---

## 👕 Project 01 · 심청이 (Simcheong)

<div align="center">
  <img width="104" height="104" alt="심청이 로고" src="https://raw.githubusercontent.com/fashion-agent-team/.github/main/profile/images/simcheong-logo.png" />
  <h3>말로 묻고, 카메라로 확인하는 시각장애인용 음성 AI 패션 에이전트</h3>
  <p><em>"설명해 주는 앱은 있었지만, 골라 주는 앱은 없었습니다."</em></p>
  <p>📅 2026.10.27 ~ 2026.11.20 &nbsp;·&nbsp; 👥 팀 인당수의 밤 (3명) &nbsp;·&nbsp; 🎤 조선대 AI부트캠프사업단 프로젝트 경진대회</p>
</div>

<p align="center"><img src="https://raw.githubusercontent.com/fashion-agent-team/.github/main/profile/images/charts/1122b-effort-hero.png" width="100%" alt="25일 동안 모델 학습 176시간 이상, 눈 화장 반복 학습 396판, 비교한 모델·방식 109가지, 머지한 PR 299개, 커밋 811개, 테스트 578개"/></p>

<table align="center">
  <tr>
    <td align="center" valign="top" width="20%"><img src="https://raw.githubusercontent.com/fashion-agent-team/.github/main/profile/images/app/1122-01-greeting.png" width="140" alt="먼저 인사"/><br/><sub>음성 온보딩</sub></td>
    <td align="center" valign="top" width="20%"><img src="https://raw.githubusercontent.com/fashion-agent-team/.github/main/profile/images/app/1122-08-advice.png" width="140" alt="오늘의 추천"/><br/><sub>날씨·일정 기반 추천</sub></td>
    <td align="center" valign="top" width="20%"><img src="https://raw.githubusercontent.com/fashion-agent-team/.github/main/profile/images/app/1122-20-cam-outfit.png" width="140" alt="카메라로 옷 확인"/><br/><sub>버튼 없는 옷 확인</sub></td>
    <td align="center" valign="top" width="20%"><img src="https://raw.githubusercontent.com/fashion-agent-team/.github/main/profile/images/app/1122-14-closet-list.png" width="140" alt="내 옷장"/><br/><sub>자동 누적 내 옷장</sub></td>
    <td align="center" valign="top" width="20%"><img src="https://raw.githubusercontent.com/fashion-agent-team/.github/main/profile/images/app/1122-26-cam-face.png" width="140" alt="화장 확인"/><br/><sub>자체 모델 얼굴 확인</sub></td>
  </tr>
</table>

### 🙋 담당 영역 및 정량 성과

| 담당 파트 | 구현 내용 | 검증 성과 (Before → After) |
| --- | --- | --- |
| 👚 [**mcp-closet**](https://github.com/fashion-agent-team/mcp-closet) *(단독)* | `multilingual-e5` 글 벡터 + `pgvector` RAG 검색, `FashionSigLIP` 768D 사진 벡터 평균화 & **WCCN 보정 행렬**, 애매한 중복만 GPT 비교(`closet_merge`) | 같은 옷 매칭 **36% → 78%** (오탐 **2.2% → 1.4%**)<br/>실측 저장 속도 **16~20ms**, 기준값 0.60 실측 |
| 💄 [**mcp-face-check**](https://github.com/fashion-agent-team/mcp-face-check) *(화장 대칭)* | 얼굴 분할 모델 4종 비교 후 `BiSeNet ResNet34` 채택, CelebA 좌우 비교 CNN, FFHQ 실사진 p95 기준값, **ResNet18 눈화장 앙상블** (396판 · 101.6h) | 눈썹 길이 검출 **22% → 84%** · 두께 **51% → 92%**<br/>눈화장 실사진 검출 **10% → 78.6%**, 오탐 **63% → 31%** |
| 🌤 [**mcp-weather**](https://github.com/fashion-agent-team/mcp-weather) *(단독)* | 16일 기온·체감·일교차·강수량 기반 겉옷/우산 가이드, Caffeine 30분 캐시, 네트워크 장애 시 **Open-Meteo → MET Norway** 자동 폴백 | 3개 기상 출처 5개 도시 비교 선정<br/>학교 망 타임아웃 무중단 폴백 확보 |
| 👕 **옷 종류 정확도 보강** | `mcp-clothes-state` 애매한 결과만 글 벡터 재판정 및 GPU 대형 모델(`SigLIP2 so400m-embed`) 재확인 파이프라인 추가 | 입은 옷 정확도 **66% → 75.5%**<br/>빈 벽 오탐 **60장 → 0장** |
| 📱 **음성·UI · 젯슨 2대 배포** | Azure Speech 4종 도입 및 TTS 교착(문장당 9초) 해결, 고대비 **"인당수의 밤"** UI 개편, Jetson Orin Nano 8GB 2대 분리 배포·아키텍처·ERD·CI 80% | 앱 테스트 커버리지 **72% → 81.6%**<br/>단일 8GB OOM 해결 및 상시 운영 달성 |

<details>
<summary><b>🏗 시스템 아키텍처 (v11) · 정규화 ERD (v14) 보기</b></summary>
<br/>
<p align="center"><img src="https://raw.githubusercontent.com/fashion-agent-team/.github/main/profile/images/architecture-v11.png" width="100%" alt="심청이 아키텍처 v11"/></p>

- **요청 흐름 ①~⑦**: 앱 → `simcheong.java21.net` → Tailscale Funnel(HTTPS) → 젯슨 안 Nginx → 내부망 HTTP `gateway` → `agent` → MCP 서버 5개
- **Jetson Orin Nano 8GB 2대 분산 운영**: 앱 서버 젯슨(`gateway`·`agent`·`schedule`·`closet`·`so400m-embed`·PostgreSQL 17·Redis 7) ↔ Tailscale 사설망 ↔ 모델 서버 젯슨(`weather`·`clothes-state`·`face-check`)
- **프라이버시 우선**: 얼굴·치아 사진과 모델 학습 데이터는 외부 AI로 전송하지 않고 자체 ONNX 모델로만 추론

<p align="center"><img src="https://raw.githubusercontent.com/fashion-agent-team/.github/main/profile/images/erd-v14-designer.png" width="100%" alt="심청이 ERD v14"/></p>

- 서비스별 독립 스키마(`account` · `schedule` · `closet`), 테이블 11개, CHECK 제약 20개, `pgvector` HNSW 인덱스 적용

</details>

<details>
<summary><b>📈 25일 개발·모델 학습 기록 & 전체 레포지토리 8개 보기</b></summary>
<br/>
<p align="center"><img src="https://raw.githubusercontent.com/fashion-agent-team/.github/main/profile/images/charts/1122-effort-training.png" width="100%" alt="모델 학습 시간"/></p>
<p align="center"><img src="https://raw.githubusercontent.com/fashion-agent-team/.github/main/profile/images/charts/1122-effort-daily.png" width="100%" alt="날짜별 머지 PR"/></p>

| 레포지토리 | 역할 |
| --- | --- |
| [fashion-agent](https://github.com/fashion-agent-team/fashion-agent) | Flutter 모바일 앱, OpenAPI·MCP 계약 문서, 배포 설정 |
| [fashion-agent-gateway](https://github.com/fashion-agent-team/fashion-agent-gateway) | Spring Cloud Gateway 단일 진입점, JWT 인증, STT·TTS |
| [fashion-agent-agent](https://github.com/fashion-agent-team/fashion-agent-agent) | Spring AI ChatClient + GPT-5.4-mini 판단·오케스트레이션 |
| [mcp-weather](https://github.com/fashion-agent-team/mcp-weather) ⭐ | 오늘·16일 예보, Open-Meteo · MET Norway 폴백 |
| [mcp-schedule](https://github.com/fashion-agent-team/mcp-schedule) | 일정 CRUD, 카카오 로컬 장소 분류, 아침 브리핑 |
| [mcp-clothes-state](https://github.com/fashion-agent-team/mcp-clothes-state) | YOLO26n 얼룩·찢어짐·종류, 색 CNN, SigLIP+LoRA 무늬 |
| [mcp-face-check](https://github.com/fashion-agent-team/mcp-face-check) ⭐ | BiSeNet + 좌우 비교 CNN + ResNet18 눈화장 앙상블 · 치아 분류 |
| [mcp-closet](https://github.com/fashion-agent-team/mcp-closet) ⭐ | `pgvector` RAG 검색, `FashionSigLIP` 중복 옷 병합 |

<sub>⭐ 단독 또는 핵심 담당 레포지토리 · 🎤 <a href="https://github.com/fashion-agent-team">팀 인당수의 밤 전체 문서 보기</a></sub>

</details>

---

## 🏮 Project 02 · Blogville

> **티스토리형 블로그 + 16×16 2.5D 픽셀아트 마을 & 캐릭터 성장 플랫폼**  
> 🌐 운영 사이트: [unqiuepcg.java21.net](https://unqiuepcg.java21.net) &nbsp;·&nbsp; 💻 코드: [handsomeguen/blogville](https://github.com/handsomeguen/blogville) &nbsp;·&nbsp; 📚 명세(Spec-Kit): [handsomeguen/docs](https://github.com/handsomeguen/docs)

| 영역 | 핵심 구현 내용 |
| --- | --- |
| **블로그 · 에디터** | 가입 시 `/@주소` 블로그 자동 개설, Tiptap 3 에디터(표·사진·파일 첨부), 2단계 카테고리, 위젯(7일 방문자·관심 종목), RSS · sitemap |
| **2.5D 도트 마을** | 코드 기반 16×16 픽셀아트 Canvas 렌더링(`src/lib/art`), 내 집·이웃 집·광장·낚시터·농장·옷가게·미용실·친구 마을 놀러 가기 |
| **인증 · 운영 관리** | `better-auth` 세션 + OAuth2(구글·카카오·네이버), 로그인 5회 실패 잠금, `/admin` 통계·금지어·감사 로그·공지 블로그(`/@notice`) |
| **품질 · 무중단 배포** | Spec-Kit(`spec → plan → tasks`) 명세 선행, Vitest 단위 + Playwright E2E CI 게이트, GitHub Actions → Docker → **Nginx Blue-Green 무중단 배포** |

<details>
<summary><b>⚙️ Blogville 무중단 배포 아키텍처 (Blue-Green) 보기</b></summary>
<br/>

```mermaid
flowchart LR
  U[Browser] --> P["Nginx Reverse Proxy<br/>bv8400-nginx :8400"]
  P -->|Active Traffic| B["Blue Container<br/>bv8400-blue :8401"]
  P -.->|Zero-Downtime Switch| G["Green Container<br/>bv8400-green :8402"]
  B --> DB[(PostgreSQL 16)]
  G --> DB
  B --> F[(Shared uploads/)]
  G --> F
```

- `feature → develop → release → main` Git Flow 브랜치 보호 및 자동 검사(`typecheck`, `lint`, `unit`, `e2e`) 통과 시에만 병합
- `main` 병합 시 Docker 이미지 빌드 → SSH 배포 → 헬스 체크 통과 후 Nginx 트래픽 무중단 전환(`run.sh` / 즉시 복구 `rollback.sh`)

</details>

---

## 🛠 Tech Stack

| 구분 | 기술 |
| :--- | :--- |
| **Backend** | ![Java](https://img.shields.io/badge/Java_21-007396?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring AI](https://img.shields.io/badge/Spring_AI_(MCP)-6DB33F?style=flat-square&logo=spring&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) |
| **AI · Vision** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white) ![FashionSigLIP](https://img.shields.io/badge/FashionSigLIP·SigLIP2-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![BiSeNet](https://img.shields.io/badge/BiSeNet·ResNet18-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI_GPT-412991?style=flat-square&logo=openai&logoColor=white) ![Jetson](https://img.shields.io/badge/Jetson_Orin-76B900?style=flat-square&logo=nvidia&logoColor=white) |
| **Data · Storage** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_17-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Drizzle](https://img.shields.io/badge/Drizzle_ORM-C5F74F?style=flat-square&logo=drizzle&logoColor=black) ![Redis](https://img.shields.io/badge/Redis_7-DC382D?style=flat-square&logo=redis&logoColor=white) ![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white) |
| **DevOps · Test** | ![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx_Blue--Green-009639?style=flat-square&logo=nginx&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) |
| **App · Tools** | ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![Azure Speech](https://img.shields.io/badge/Azure_Speech-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Git Flow](https://img.shields.io/badge/Git_Flow-F05032?style=flat-square&logo=git&logoColor=white) ![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white) |

---

## 📊 GitHub Analytics

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=chang0580&theme=github_dark" width="96%" alt="ChangGeun Park GitHub Profile Details" />
  <br/><br/>
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=chang0580&hide_border=true&background=0d1117&ring=d97706&fire=f59e0b&currStreakLabel=f3ebdd&sideLabels=a9b1d1&dates=8b949e&stroke=30363d&currStreakNum=ffffff&sideNums=ffffff" width="49%" alt="GitHub Streak" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=chang0580&theme=github_dark&utcOffset=9" width="46%" alt="Productive Time (KST)" />
</div>

---

## 🌙 Currently Focusing On

- 🏮 **Blogville** 고도화 및 무중단 실서비스 운영 *(릴리스 노트 자동화 · 기능 확장)*
- 👕 **심청이** 조선대학교 AI부트캠프사업단 프로젝트 경진대회 발표 준비 *(2026.12.08)*
- 📚 **정보처리기사** 자격증 취득 및 백엔드·AI 시스템 아키텍처 심화 학습

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8b5418,50:7c3a3e,100:681d5c&height=100&section=footer" width="100%" alt="" />
