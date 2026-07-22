<p align="center">
  <!-- TODO: 로고 이미지 업로드 후 src 교체 -->
  <img width="1200" height="1200" alt="image" src="https://github.com/user-attachments/assets/c88484a7-e21b-4b6e-9752-b669d9aef1ec" />
</p>

<h1 align="center">PROJECT NAME</h1>

<p align="center">
  <strong>AI 앱 프롬프트 자동 모의해킹(레드팀) 도구</strong><br/>
  <sub> AI 챗봇·에이전트에 프롬프트 인젝션·탈옥·데이터 유출을 자동 공격해 취약점을 분석합니다</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black"/>
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3.9-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL%20(pgvector)-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/AWS-Deployed-FF9900?style=flat-square&logo=amazonaws&logoColor=white"/>
</p>

<p align="center">
  <a href="#-introduction">Introduction</a> •
  <a href="#-demo">Demo</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-erd">ERD</a> •
  <a href="#-api-documentation">API</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-monitoring">Monitoring</a> •
  <a href="#-getting-started">Getting Started</a> •
  <a href="#-team">Team</a>
</p>

---

# 📣 Introduction

<p align="center">
  <!-- TODO: 소개 GIF/이미지 업로드 후 교체 -->
2025 OWASP 기준 LLM 보안 위협 1위가 바로 ‘프롬프트 인젝션’입니다. 이 문제 누군가는 막아야 하지 않을까요?
그래서 저희는 REDI를 만들었습니다 !
</p>

## URL
> <!-- TODO: 서비스 배포 URL -->
> https://team-f-frontend.vercel.app

## MEDIUM
> <!-- TODO: 미디엄 글 링크 -->
> https://medium.com/...

# 🎬 Demo

## 표적 등록
> 공격할 AI 챗봇·에이전트 앱을 등록하고 인증정보를 설정합니다.
<p align="center">
  <!-- TODO: 데모 GIF -->
  <img src="https://via.placeholder.com/800x400?text=Target+Registration" alt="Target Registration"/>
</p>

## 자동 스캔 (진화형 공격 루프)
> 검증된 공격 데이터베이스에서 표적에 맞는 공격을 골라 자동으로 발사하고, 성공한 공격을 진화시킵니다.
<p align="center">
  <!-- TODO: 데모 GIF -->
  <img src="https://via.placeholder.com/800x400?text=Auto+Scan" alt="Auto Scan"/>
</p>

## 취약점 리포트
> AI 요약·취약점 히트맵·MITRE ATLAS 기법 매핑·재현 가능한 공격 코드를 리포트로 제공합니다.
<p align="center">
  <!-- TODO: 데모 GIF -->
  <img src="https://via.placeholder.com/800x400?text=Report" alt="Report"/>
</p>

## 스캔 이력 관리
> 과거 스캔 기록을 볼 수 있으며 스캔간의 차이점을 분석합니다.
<p align="center">
  <!-- TODO: 데모 GIF -->
  <img src="https://via.placeholder.com/800x400?text=Live+Streaming" alt="Live Streaming"/>
</p>

# 🏗 System Architecture
<!-- TODO: 기획/docs/assets/시스템아키텍처.png 업로드 후 src 교체 -->
<img width="1784" height="1280" alt="image" src="https://github.com/user-attachments/assets/4205cd81-be92-46d1-93c4-6d47245e5017" />


```
React(Vite·TS, Vercel)  ──HTTPS──▶  NGINX  ──▶  FastAPI ──┬── SSE(Postgres 폴링) ──▶ 실시간 진행
                                                          │
                                          RabbitMQ(브로커) ──▶ Celery Worker(진화 엔진)
                                                          │        │
                      Redis(캐시) ◀───────────────────────┘        ├─ 씨앗검색: PostgreSQL + pgvector
                                                                   ├─ 변이/발사: Ollama(로컬LLM) → 취약 표적앱
                                                                   └─ 판정: 룰 → 카나리 → Haiku(폴백)
관측성: Prometheus ──▶ Grafana 대시보드
```

- **UI/Gateway** — React(Vite·TS·Vercel) → NGINX 리버스 프록시
- **API/Worker** — FastAPI(등록·트리거·조회·SSE) + Celery(진화 엔진 비동기 실행)
- **Broker/Cache** — RabbitMQ(태스크 브로커) + Redis(캐시)
- **실시간** — 워커가 `scan_events` 기록 → FastAPI가 `id>after` 폴링 SSE 스트림
- **데이터** — PostgreSQL + pgvector(진화 계보 + 공격 데이터베이스 벡터검색)
- **LLM** — Ollama(위험 프롬프트 생성 격리) + Claude Haiku(애매 판정 폴백, 극소수)
- **배포** — AWS EC2 + RDS(백엔드) / Vercel(프론트) / GitHub Actions(CI/CD)

# 🔑 ERD
<!-- TODO: 기획/docs/assets/airedteam-erd.png 업로드 후 src 교체 -->
<img width="100%" src="https://via.placeholder.com/1000x620?text=ERD" alt="ERD"/>

# 📗 API Documentation
<!-- TODO: Swagger 캡처 -->
<img width="100%" src="https://via.placeholder.com/1200x400?text=API+Docs" alt="API Documentation"/>

# 💻 Tech Stack

<table>
  <tr>
    <th width="140">Category</th>
    <th>Technologies</th>
  </tr>
  <tr>
    <td align="center"><b>Frontend</b></td>
    <td>
      <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black"/>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
      <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Backend</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
      <img src="https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white"/>
      <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white"/>
      <img src="https://img.shields.io/badge/NGINX-009639?style=for-the-badge&logo=nginx&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td align="center"><b>AI / ML</b></td>
    <td>
      <img src="https://img.shields.io/badge/Claude-191919?style=for-the-badge&logo=anthropic&logoColor=white"/>
      <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white"/>
      <img src="https://img.shields.io/badge/MITRE%20ATLAS-C8102E?style=for-the-badge&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Database</b></td>
    <td>
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
      <img src="https://img.shields.io/badge/pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
      <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Infrastructure</b></td>
    <td>
      <img src="https://img.shields.io/badge/AWS%20EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white"/>
      <img src="https://img.shields.io/badge/AWS%20RDS-527FFF?style=for-the-badge&logo=amazonrds&logoColor=white"/>
      <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white"/>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
      <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Collaboration</b></td>
    <td>
      <img src="https://img.shields.io/badge/Slack-4A154B?style=for-the-badge&logo=slack&logoColor=white"/>
      <img src="https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white"/>
      <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white"/>
      <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
    </td>
  </tr>
</table>

# 📊 Monitoring

**Prometheus + Grafana**로 스캔 엔진을 실시간 관측합니다. (`docker-compose.obs.yml`)

## Grafana Dashboard — AI Red-Team 스캔 관측성
<!-- TODO: Grafana 대시보드 캡처 업로드 후 src 교체 -->
<img width="100%" src="https://via.placeholder.com/1200x500?text=Grafana+Dashboard" alt="Grafana Dashboard"/>

### 주요 지표
- **총 스캔(시작)** · **진행 중** · **침투(breach) 총계** · **총 공격 시도**
- **공격 시도율**(판정별, /s)
- **표적(LLM) 응답지연** p50 / p95
- **판정 계층 분포**(judge stage: 룰 → 카나리 → LLM)
- **ATLAS 기법별 침투 수**
- **스캔 소요시간** p95

### Prometheus 수집 대상
- `backend` (FastAPI :8000) · `worker` (Celery :9200) · `prometheus`

# 🚀 Getting Started

## Prerequisites
- Node.js 20+ (Frontend)
- Python 3.9 (Backend, 시스템 `/usr/bin/python3`)
- Docker & Docker Compose
- PostgreSQL 15+ (pgvector 확장)
- Ollama (로컬 LLM)

## 1. Clone Repository
```bash
git clone https://github.com/2026-Techeer-Summer-Bootcamp-Team-F/backend.git
git clone https://github.com/2026-Techeer-Summer-Bootcamp-Team-F/frontend.git
```

## 2. Frontend Setup
```bash
cd frontend
npm install
npm run dev
# http://localhost:5173 에서 실행
```

## 3. Backend Setup
```bash
cd backend
cp .env.example .env
# .env 파일에 API 키 및 환경변수 설정
```

<details>
<summary><b>📋 Required Environment Variables</b></summary>

```bash
# Database
DATABASE_URL=postgresql://user:password@host:5432/redteam

# Redis (Celery broker)
REDIS_URL=redis://localhost:6379/0

# AI Services
ANTHROPIC_API_KEY=sk-ant-xxxxx
OLLAMA_HOST=http://localhost:11434
```
</details>

## 4. Run with Docker
```bash
docker-compose up -d
```

# 👥 Team

<table>
  <tr>
    <td align="center" width="150">
      <a href="https://github.com/kmssss56">
        <!-- TODO: 프로필 사진 교체 -->
        <img src="https://via.placeholder.com/100?text=Photo" width="100" height="100" style="border-radius:50%"/><br/>
        <sub><b>강민서</b></sub>
      </a><br/>
      <sub>Team Leader</sub><br/>
      <sub>Backend, Engine</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/">
        <img src="https://via.placeholder.com/100?text=Photo" width="100" height="100" style="border-radius:50%"/><br/>
        <sub><b>팀원 2</b></sub>
      </a><br/>
      <sub>Team Member</sub><br/>
      <sub>Backend</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/">
        <img src="https://via.placeholder.com/100?text=Photo" width="100" height="100" style="border-radius:50%"/><br/>
        <sub><b>팀원 3</b></sub>
      </a><br/>
      <sub>Team Member</sub><br/>
      <sub>Frontend</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/">
        <img src="https://via.placeholder.com/100?text=Photo" width="100" height="100" style="border-radius:50%"/><br/>
        <sub><b>팀원 4</b></sub>
      </a><br/>
      <sub>Team Member</sub><br/>
      <sub>Frontend</sub>
    </td>
  </tr>
</table>

<br/>

---

<p align="center">
  <sub>Built with 🦝 by Team F | Techeer 2026 Summer Bootcamp</sub>
</p>
