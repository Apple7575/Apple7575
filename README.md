<p align="center">
  <img src="assets/portfolio-banner.svg" alt="Sucheol Jang — Software and Applied AI engineering portfolio" width="100%" />
</p>

<p align="center">
  <a href="mailto:superstarrypassion@gmail.com"><img alt="Email Sucheol Jang" src="https://img.shields.io/badge/Email-Let's_talk-136F63?style=flat-square" /></a>
  <a href="https://github.com/Apple7575?tab=repositories"><img alt="Explore repositories" src="https://img.shields.io/badge/GitHub-Repositories-26374A?style=flat-square&amp;logo=github" /></a>
</p>

[English](#hi-im-sucheol) · [한국어](#한국어-소개)

## Hi, I'm Sucheol

I'm an **Electrical Engineering graduate building software and applied AI projects at SSAFY**. I enjoy turning an ambiguous problem into clear requirements, working features, and checks that make the result assessable.

My experience connects **software development, AI-assisted workflows, RF research, and embedded systems**. I'm exploring **junior software and backend roles in South Korea, the United States, and Australia**, with additional interests in applied AI, cloud, and electrical engineering.

**Start here:** [Project case studies](#selected-projects) · [Technical experience](#technical-experience) · [Background](#background) · [Contact](#contact)

## 한국어 소개

안녕하세요, 장수철입니다. 전기공학을 전공했고, SSAFY에서 소프트웨어 개발과 AI 응용 프로젝트를 진행하고 있습니다. 한국을 비롯해 미국과 호주의 주니어 소프트웨어·백엔드 직무에 관심이 있습니다.

- **[모두의 복약](https://github.com/modubokyak-com/app):** 복약 알림을 설정하고 약과 영양제의 조합을 점검할 수 있는 앱입니다.
- **[어디로그](https://github.com/Apple7575/eodilog):** 친구들과 여행 후보지를 모으고, 투표로 고른 장소를 공동 일정으로 만드는 Android 앱입니다.
- **[모두의 프롬프트](portfolio/everyones-prompt.md):** AI가 수정한 코드를 테스트하며 프롬프트 작성법을 연습하는 서비스입니다. PM으로 Java 과제와 평가 기준을 설계했습니다.
- **[멍백홈](https://github.com/Apple7575/meongbackhome11):** 유실견 신고와 목격 정보를 모아 보호자가 제보를 확인할 수 있도록 돕는 모바일 웹 서비스입니다.

## Selected projects

### 01 / Modubokyak (모두의 복약)

A mobile app for medication reminders and checking combinations of medicines and supplements. The GIF shows the public web check and a documented app screen; no medication history was entered.

<img src="assets/modubokyak-preview.gif" width="320" alt="Modubokyak: the public combination-check flow and app screen / 모두의 복약: 복용 점검 웹·앱 화면" />

**My role / 담당:** I designed and built the app end to end, including the React Native client, Supabase backend, and testing. / 앱 기획·설계부터 React Native 앱, Supabase 백엔드, 테스트까지 단독으로 진행했습니다.

**What I built / 구현한 내용:** An account-scoped offline queue, one database record per scheduled dose, and a revision check that keeps stale responses from overwriting newer reminder changes. / 계정별 오프라인 큐, 복약 일정별 기록 중복 방지, 지연된 응답이 최신 알림 변경 사항을 덮어쓰지 않도록 하는 버전 비교를 구현했습니다.

[App repository](https://github.com/modubokyak-com/app) · [Public web check](https://modubokyak.com/check/) · [Engineering case study / 설계 사례](https://github.com/modubokyak-com/app/blob/main/docs/portfolio/PROJECT_CASE_STUDY_KO.md) · [Existing test evidence / 기존 검증 자료](https://github.com/modubokyak-com/app/blob/main/docs/portfolio/EVIDENCE.md)

<details>
<summary>Planned reliability tests / 추가 검증 계획</summary>

These are planned end-to-end scenarios, not new implementation or test results. / 아래는 추가로 검증할 시나리오이며, 새로 구현했거나 테스트를 완료했다는 뜻은 아닙니다.

1. **Correctness under retries / 재시도 시 정합성:** Drop the response after the server saves a dose record, then retry. Verify that exactly one record remains and a late response cannot erase a newer change. / 서버 저장 후 응답이 유실되도록 한 뒤 재시도해, 기록이 하나만 남고 지연 응답이 최신 변경을 지우지 않는지 확인합니다.
2. **Source of truth / 데이터 기준:** Edit a reminder while an older server snapshot is in flight. Verify that the newer edit wins and remains after the app restarts. / 이전 서버 조회 응답을 기다리는 중 알림을 수정해, 최신 변경이 유지되고 앱을 재시작해도 보존되는지 확인합니다.
3. **Graceful degradation / 오프라인 복구:** Record a dose offline, restart the app, and reconnect. Verify that the pending change survives, syncs to the correct account, and is not duplicated. / 오프라인에서 복약을 기록한 뒤 앱을 재시작하고 재연결해, 미전송 변경이 보존되고 올바른 계정에 중복 없이 반영되는지 확인합니다.

</details>

### 02 / Eodilog (어디로그)

An Android app for planning trips with friends. Collect places, vote on where to go, and turn the results into a shared itinerary. The GIF uses the project's test data.

<img src="assets/eodilog-preview.gif" width="320" alt="Eodilog: group trips, voting, and a shared itinerary / 어디로그: 여행 목록, 투표, 공동 일정" />

[Project repository](https://github.com/Apple7575/eodilog)

### 03 / Everyone's Prompt (모두의 프롬프트)

A coding practice service where learners prompt an AI to change code, inspect the diff, and run tests. As PM, I designed Java challenges and evaluation criteria covering expected behavior, edge cases, and preservation of existing interfaces. The GIF is a local walkthrough using fixed demo responses.

<img src="assets/everyones-prompt-preview.gif" width="720" alt="Everyone's Prompt: exercise selection, code edits, and grading / 모두의 프롬프트: 문제 선택, 코드 변경, 채점" />

[My contribution](portfolio/everyones-prompt.md) · [Team repository](https://github.com/ddingorang/itsourprompt)

### 04 / MeongBackHome (멍백홈)

A mobile web app that brings lost-dog reports and sightings together so owners can review tips. The GIF shows repository screenshots of the homepage, example listings, and a report detail page.

<img src="assets/meongbackhome-preview.gif" width="320" alt="MeongBackHome: homepage, example listings, and a sample report / 멍백홈: 홈, 예시 목록, 신고 상세" />

[Project repository](https://github.com/Apple7575/meongbackhome11)

<details>
<summary>Additional projects / 다른 프로젝트</summary>

### DdakKok
**AI-assisted ingredient review for child-specific allergy and health profiles**  
**Role:** Frontend lead; product/AI architecture and integration contributor · May–June 2026

I helped connect the product workflow, AI architecture, and frontend experience. Our team received the **Korea Chamber of Commerce and Industry Chairperson's Award** at the **2026 SSAFY × Kakao Tech AI Hackathon**.

[**Read my contribution →**](portfolio/ddakkok.md) · [Frontend repository](https://github.com/peanut-works/ddakkok-web) · [English demo guide](portfolio/ddakkok-frontend-guide.md)

### GameCast
**Collaborative game-room, recording, and AI-assisted highlight workflow**  
**Role:** Frontend contributor & AI media-processing prototype contributor · UMC-GameCast team project · July 2025

Built the React/TypeScript game waiting-room UI, including participant frames and an application-selection modal, and introduced route-based navigation with React Router. Also prototyped an audio-driven highlight workflow in Python: detecting high-energy moments, generating subtitles with Whisper, experimenting with speaker diarization, and exposing upload and processing endpoints.

<p align="center">
  <img src="assets/gamecast/waiting-room.png" width="49%" alt="GameCast waiting room" />
  <img src="assets/gamecast/subtitle-editor.png" width="49%" alt="GameCast subtitle editor" />
</p>

[**Read my contribution →**](portfolio/gamecast.md) · [Figma UI design](https://www.figma.com/design/RbjgIaC3PpoGiOjXfc5Kz4/UMC-%EA%B2%9C%EC%BC%80?node-id=1002-24458&p=f&t=wh49YQ0i59rwGTYd-0) · [Team web-service repository](https://github.com/UMC-GameCast/gamecast-web-service) · [Waiting-room UI & routing PR](https://github.com/UMC-GameCast/gamecast-web-service/pull/8) · [Highlight workflow PR](https://github.com/UMC-GameCast/gamecast-web-service/pull/10)

### Wireless Oxygen Concentration Controller
**An embedded monitoring and wireless-control prototype**  
**Role:** Sensor integration, circuits, programming, and wireless control · Capstone · 2024

Integrated oxygen sensing, circuit design, control logic, and wireless communication. **Silver Prize, 2024 Capstone Design Competition.** Public source and demo materials are not currently linked.

</details>

<sub>Team repositories show the complete team system. The case studies separate my individual contribution from team implementation. Presentation demos and mock data are identified in the linked guides.</sub>

## Technical experience

| Area | Experience |
| :--- | :--- |
| **Languages** | Python · Java · SQL |
| **Backend and data** | Django · REST APIs · PostgreSQL · Docker |
| **Applied AI** | AI-assisted workflows · prompt-based coding challenges · evaluation criteria |
| **Engineering** | Embedded systems · RF plasma etching · impedance matching · PLECS · oscilloscopes |

## Background

**University** — B.Eng. in Electrical Engineering, February 2026  
Minor in New Energy Engineering · Accredited engineering curriculum

**Undergraduate Research Assistant** — University, March 2024–June 2025  
RF plasma etching and impedance matching; PLECS and oscilloscope-based measurement and analysis

**Samsung Software & AI Academy** — Non-degree software and AI training, 2026–present

## Recognition

| Year | Award |
| :--- | :--- |
| **2026** | Korea Chamber of Commerce and Industry Chairperson's Award · SSAFY × Kakao Tech AI Hackathon · DdakKok team |
| **2025** | Major Track Grand Prize · University President's Award · JBNU SW·AI Competition |
| **2024** | Silver Prize · Capstone Design Competition |

## Contact

**Email:** [superstarrypassion@gmail.com](mailto:superstarrypassion@gmail.com)  
**LinkedIn:**   
Based in Seoul, South Korea · Open to roles in South Korea, the United States, and Australia

---

<details>
<summary>한국어 소개 · 추가 프로젝트 및 학습 기록</summary>

<div align="center">

# 👋 안녕하세요, 장수철입니다

SSAFY&카카오 해커톤 수상(대한상공회의소회장상) 딱콕

### 사용자 문제를 발견하고, 아이디어를 실제 서비스로 구현하는 Developer & PM

개발뿐만 아니라 서비스 기획, MVP 범위 설정, 사용자 흐름 설계와
팀 프로젝트 운영까지 함께 고민하는 개발자입니다.

현재 SSAFY에서 웹·모바일 개발과 알고리즘을 공부하며
다양한 프로젝트를 통해 실제 서비스를 만드는 경험을 쌓고 있습니다.

<br>

<a href="https://github.com/Apple7575">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white">
</a>

</div>

<br>

## 🙋‍♂️ About Me

* 💻 개발과 기획을 함께 고민하는 **Developer & PM**
* 🎓 SSAFY에서 웹·모바일 개발 및 알고리즘 학습 중
* 🧩 복잡한 문제를 작은 기능 단위로 나누어 해결하는 것을 좋아합니다.
* 📝 PRD, 기능 명세서, 사용자 흐름, 유스케이스 작성에 관심이 있습니다.
* 🚀 아이디어를 빠르게 MVP로 구현하고 검증하는 과정을 좋아합니다.
* 🤝 팀원들과 적극적으로 소통하며 프로젝트를 완성해 나가는 것을 중요하게 생각합니다.
* 📚 React, React Native, Django, Supabase를 중심으로 공부하고 있습니다.
* 🤖 AI를 활용한 개발과 프롬프트 평가·학습 서비스에 관심이 있습니다.
* 🗣️ 영어 말하기와 일본어를 꾸준히 공부하고 있습니다.

<br>

# 🛠 Tech Stack & Tools

> 프로젝트에서 사용했거나 현재 학습하고 있는 기술입니다.

## 💬 Languages

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
  <img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white">
  <img src="https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white">
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white">
</p>

## 🎨 Frontend

<p>
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black">
  <img src="https://img.shields.io/badge/React_Native-61DAFB?style=for-the-badge&logo=react&logoColor=black">
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white">
  <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white">
  <img src="https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white">
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white">
  <img src="https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white">
  <img src="https://img.shields.io/badge/Responsive_Web-02569B?style=for-the-badge&logo=googlechrome&logoColor=white">
</p>

## ⚙️ Backend

<p>
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white">
  <img src="https://img.shields.io/badge/Django_REST_Framework-A30000?style=for-the-badge&logo=django&logoColor=white">
  <img src="https://img.shields.io/badge/REST_API-009688?style=for-the-badge&logo=fastapi&logoColor=white">
  <img src="https://img.shields.io/badge/Next.js_Server_Actions-000000?style=for-the-badge&logo=nextdotjs&logoColor=white">
  <img src="https://img.shields.io/badge/Supabase_Edge_Functions-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white">
  <img src="https://img.shields.io/badge/Authentication-6C47FF?style=for-the-badge&logo=auth0&logoColor=white">
  <img src="https://img.shields.io/badge/OAuth-4285F4?style=for-the-badge&logo=google&logoColor=white">
</p>

## 🗄️ Database & Storage

<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">
  <img src="https://img.shields.io/badge/PostGIS-336791?style=for-the-badge&logo=postgresql&logoColor=white">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white">
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white">
  <img src="https://img.shields.io/badge/Supabase_Storage-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white">
  <img src="https://img.shields.io/badge/Database_Modeling-4479A1?style=for-the-badge&logo=databricks&logoColor=white">
</p>

## ☁️ Cloud, Deployment & Infrastructure

<p>
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white">
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white">
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black">
  <img src="https://img.shields.io/badge/FCM-FFCA28?style=for-the-badge&logo=firebase&logoColor=black">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white">
  <img src="https://img.shields.io/badge/Expo_EAS-000020?style=for-the-badge&logo=expo&logoColor=white">
</p>

## 🗺️ Maps & External APIs

<p>
  <img src="https://img.shields.io/badge/Kakao_Map_API-FFCD00?style=for-the-badge&logo=kakao&logoColor=black">
  <img src="https://img.shields.io/badge/Public_Data_API-2468A2?style=for-the-badge&logo=opendata&logoColor=white">
  <img src="https://img.shields.io/badge/RESTful_API-009688?style=for-the-badge&logo=fastapi&logoColor=white">
  <img src="https://img.shields.io/badge/OpenAPI-6BA539?style=for-the-badge&logo=openapiinitiative&logoColor=white">
</p>

## 🤖 AI & Development Workflow

<p>
  <img src="https://img.shields.io/badge/ChatGPT-10A37F?style=for-the-badge&logo=openai&logoColor=white">
  <img src="https://img.shields.io/badge/OpenAI_API-412991?style=for-the-badge&logo=openai&logoColor=white">
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white">
  <img src="https://img.shields.io/badge/AI_Assisted_Development-000000?style=for-the-badge&logo=githubcopilot&logoColor=white">
  <img src="https://img.shields.io/badge/Prompt_Engineering-8A2BE2?style=for-the-badge&logo=openai&logoColor=white">
  <img src="https://img.shields.io/badge/Prompt_Evaluation-5C2D91?style=for-the-badge&logo=probot&logoColor=white">
  <img src="https://img.shields.io/badge/STT-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white">
  <img src="https://img.shields.io/badge/LLM-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white">
</p>

## 🔧 Development Tools

<p>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white">
  <img src="https://img.shields.io/badge/GitLab-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white">
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white">
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white">
  <img src="https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white">
  <img src="https://img.shields.io/badge/pnpm-F69220?style=for-the-badge&logo=pnpm&logoColor=white">
  <img src="https://img.shields.io/badge/pip-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Chrome_DevTools-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white">
  <img src="https://img.shields.io/badge/Git_Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white">
</p>

## 🎯 Planning, Design & Collaboration

<p>
  <img src="https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white">
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white">
  <img src="https://img.shields.io/badge/Canva-00C4CC?style=for-the-badge&logo=canva&logoColor=white">
  <img src="https://img.shields.io/badge/Slack-4A154B?style=for-the-badge&logo=slack&logoColor=white">
  <img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white">
  <img src="https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white">
  <img src="https://img.shields.io/badge/Agile-2496ED?style=for-the-badge&logo=scrumalliance&logoColor=white">
  <img src="https://img.shields.io/badge/Scrum-6DB33F?style=for-the-badge&logo=scrumalliance&logoColor=white">
  <img src="https://img.shields.io/badge/PRD-7952B3?style=for-the-badge&logo=readthedocs&logoColor=white">
  <img src="https://img.shields.io/badge/User_Flow-FF4785?style=for-the-badge&logo=storybook&logoColor=white">
  <img src="https://img.shields.io/badge/Wireframe-F24E1E?style=for-the-badge&logo=figma&logoColor=white">
</p>

## 💻 Development Environment

<p>
  <img src="https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white">
  <img src="https://img.shields.io/badge/Windows-0078D4?style=for-the-badge&logo=windows11&logoColor=white">
  <img src="https://img.shields.io/badge/Chrome-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white">
</p>

<br>

# 🚀 Projects

## 🐶 멍백홈

> 유실견의 목격 정보를 시간순 지도에 모아 보호자와 구조 활동가가 빠르게 확인할 수 있도록 돕는 서비스

### 주요 기능

* 실종 사건 생성 및 공개 공유 링크·QR 제공
* 로그인 없이 모바일 웹에서 목격 정보 제보
* 실제 목격 시간을 기준으로 표시되는 타임핀 지도
* 목격 위치, 시간, 사진, 연락처 정보 관리
* 보호자용 앱에서 제보 확인 및 신뢰 상태 관리

### Tech Stack

<p>
  <img src="https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=black">
  <img src="https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white">
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img src="https://img.shields.io/badge/PostGIS-336791?style=flat-square&logo=postgresql&logoColor=white">
  <img src="https://img.shields.io/badge/Kakao_Map_API-FFCD00?style=flat-square&logo=kakao&logoColor=black">
</p>

<br>

## 🎙️ SoundLens

> 한국인 OPIc 학습자의 발음과 말하기 특성을 분석해 실행 가능한 피드백을 제공하는 AI 학습 서비스

### 주요 기능

* 10개 답변을 기반으로 한 OPIc 예상 등급 분석
* 발음, 강세, 리듬, 연결 발음 피드백
* 사용자 음성을 시각화하는 Sound Map UI
* 원어민과 사용자의 강세를 비교하는 Stress Heatmap
* 자주 틀리는 발음의 입 모양과 혀 위치 안내

### Tech Stack

<p>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white">
  <img src="https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white">
  <img src="https://img.shields.io/badge/STT-4285F4?style=flat-square&logo=googlecloud&logoColor=white">
</p>

<br>

## 🎮 GameCast

> 게임 방에서 플레이를 함께 녹화하고, 주요 장면을 하이라이트 영상과 자막으로 만드는 팀 프로젝트

### 주요 기여

* React + TypeScript 기반 게임 대기방 UI 구현: 참가자 프레임, 준비 버튼, 녹화 대상 애플리케이션 선택 모달
* React Router 기반 페이지 라우팅 및 메인·게임 생성·참가·대기방 이동 흐름 정리
* Python 오디오 에너지 분석 기반 하이라이트 구간 탐지 프로토타입
* Whisper 음성 인식·자막 생성 및 pyannote.audio 화자 분리 실험
* FastAPI 기반 영상 업로드·처리·결과 조회·다운로드 API 프로토타입

### Tech Stack

React · TypeScript · React Router · Tailwind CSS · Python · librosa · Whisper · pyannote.audio · FastAPI

[기여 사례](portfolio/gamecast.md) · [팀 저장소](https://github.com/UMC-GameCast/gamecast-web-service) · [PR #8](https://github.com/UMC-GameCast/gamecast-web-service/pull/8) · [PR #10](https://github.com/UMC-GameCast/gamecast-web-service/pull/10)

<br>

## ⚾ 야구 구단 추천 서비스

> 사용자의 응원 성향과 선호도를 분석해 어울리는 KBO 구단을 추천하는 서비스

### 주요 기능

* MBTI 형태의 질문을 활용한 구단 추천
* 응원 문화, 지역, 팀 컬러와 경기 스타일 분석
* 구단, 선수, 태그, 질문, 선택지 데이터 모델링
* 추천 결과 및 구단 상세 정보 제공

### Tech Stack

<p>
  <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white">
  <img src="https://img.shields.io/badge/DRF-A30000?style=flat-square&logo=django&logoColor=white">
  <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white">
</p>

<br>

## 📚 Django Book Service

> Django의 인증과 CRUD 구조를 학습하기 위해 제작한 도서 관리 웹 서비스

### 주요 기능

* 회원가입, 로그인, 로그아웃
* 사용자 프로필 수정 및 회원 탈퇴
* 도서 생성, 조회, 수정, 삭제
* Django ModelForm 기반 데이터 검증
* Bootstrap 기반 반응형 웹 화면

### Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white">
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white">
</p>

<br>

# 📚 Currently Learning

* React 및 React Native의 상태 관리와 렌더링 최적화
* Django REST Framework를 활용한 API 서버 개발
* Supabase 인증, 데이터베이스, 스토리지, Edge Functions
* PostgreSQL과 PostGIS를 활용한 위치 기반 데이터 처리
* 서비스 아키텍처와 도메인 설계
* 사용자 흐름, 유스케이스, 기능 명세서 작성
* 알고리즘과 문제 해결
* AI를 활용한 개발 워크플로
* 프롬프트 작성과 AI 출력 평가
* 영어 말하기와 일본어 회화

<br>

# 📊 GitHub Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Apple7575&show_icons=true&hide_border=true&count_private=true" height="165">

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Apple7575&layout=compact&hide_border=true" height="165">

<br>

<img src="https://streak-stats.demolab.com?user=Apple7575&hide_border=true">

<br>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Apple7575&theme=default">

</div>

<br>

# 📫 Contact

* GitHub: [github.com/Apple7575](https://github.com/Apple7575)

<br>

<div align="center">

### 사용자의 문제를 발견하고, 필요한 서비스를 끝까지 구현하는 개발자가 되겠습니다.

<br>

![Profile Views](https://komarev.com/ghpvc/?username=Apple7575\&style=for-the-badge)

</div>

</details>
