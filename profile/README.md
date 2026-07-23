<p align="center">
  <img width="240" alt="REDI logo" src="https://github.com/user-attachments/assets/c88484a7-e21b-4b6e-9752-b669d9aef1ec" />
</p>

<h1 align="center">REDI</h1>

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
> https://team-f-frontend.vercel.app

## MEDIUM
> https://medium.com/@rkdalstj0417/team-f-redi-e956f55ed83e

# 🎬 Demo


## 자동 스캔 (진화형 공격 루프)
> 검증된 공격 데이터베이스에서 표적에 맞는 공격을 골라 자동으로 발사하고, 성공한 공격을 진화시킵니다.
<p align="center">
  <img src="https://raw.githubusercontent.com/2026-Techeer-Summer-Bootcamp-Team-F/.github/main/profile/assets/scan-demo.gif" width="800" alt="Auto Scan Demo"/>
</p>

## 취약점 리포트
> AI 요약·취약점 히트맵·MITRE ATLAS 기법 매핑·재현 가능한 공격 코드를 리포트로 제공합니다.
<p align="center">
  <img src="https://raw.githubusercontent.com/2026-Techeer-Summer-Bootcamp-Team-F/.github/main/profile/assets/report-demo.gif" width="800" alt="Report Demo"/>
</p>

## 스캔 이력 관리
> 과거 스캔 기록을 볼 수 있으며 스캔간의 차이점을 분석합니다.
<p align="center">
  <img src="https://raw.githubusercontent.com/2026-Techeer-Summer-Bootcamp-Team-F/.github/main/profile/assets/history-demo.gif" width="800" alt="Scan History Demo"/>
</p>

# 🏗 System Architecture
<p align="center">
  <img width="900" alt="system architecture" src="https://github.com/user-attachments/assets/4205cd81-be92-46d1-93c4-6d47245e5017" />
</p>


- **UI/Gateway** — React(Vite·TS·Vercel) → NGINX 리버스 프록시
- **API/Worker** — FastAPI(등록·트리거·조회·SSE) + Celery(진화 엔진 비동기 실행)
- **Broker/Cache** — RabbitMQ(태스크 브로커) + Redis(캐시)
- **실시간** — 워커가 `scan_events` 기록 → FastAPI가 `id>after` 폴링 SSE 스트림
- **데이터** — PostgreSQL + pgvector(공격 데이터베이스 벡터검색)
- **LLM** — Ollama+ Claude Haiku
- **배포** — AWS EC2 + RDS(백엔드) / Vercel(프론트) / GitHub Actions(CI/CD)

# 🔑 ERD
<p align="center">
  <img width="960" alt="ERD" src="https://github.com/user-attachments/assets/b29f53ad-1e50-4eb6-bff8-5de3c84c633d" />
</p>


# 📗 API Documentation
> FastAPI Swagger UI 로 전체 엔드포인트를 문서화했습니다.
<p align="center">
  <img width="720" alt="Swagger API docs" src="https://github.com/user-attachments/assets/b863906c-274d-40fa-bf8b-fa94ca18b523" />
</p>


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

## Prometheus + Grafana — 스캔 엔진 실시간 지표
> `docker-compose.obs.yml` 로 스캔 엔진의 처리량·지연·판정 결과를 실시간 관측합니다.

<p align="center">
  <img width="900" alt="Grafana HTTP dashboard" src="https://github.com/user-attachments/assets/0400fa4b-7b8a-48b2-9a13-e9dc8cb4f306" />
  <img width="900" alt="Grafana scan dashboard" src="https://github.com/user-attachments/assets/5ac343c4-53b5-4b3d-bda7-03b0f3921459" />
</p>

### 주요 지표
- **총 스캔(시작)** · **진행 중** · **침투(breach) 총계** · **총 공격 시도**
- **공격 시도율**(판정별 breach / error / safe, /s)
- **표적(LLM) 응답지연 p50 / p95** · **스캔 소요시간 p95**
- **판정 계층 분포**(judge stage: rule → heuristic → haiku)
- **ATLAS 기법별 침투 수**

## Langfuse — LLM 호출 트레이싱
> 엔진이 부르는 모든 LLM 호출(공격 생성·판정·요약)을 Langfuse 로 추적합니다.

<p align="center">
  <img width="900" alt="Langfuse tracing" src="https://github.com/user-attachments/assets/f3ce405f-5bf6-4deb-862c-1e570e9991e7" />
</p>

- **judge · attacker · crescendo · code-scan · report-summary** 각 LLM 호출을 GENERATION 단위로 기록
- 호출별 **입력·출력·지연·토큰**을 추적하되, 민감한 공격 프롬프트/응답은 **마스킹(REDACTED)** 저장
- 어떤 단계가 느리고 비싼지, 판정이 어디서 LLM까지 갔는지를 한눈에 파악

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
        <img width="413" height="531" alt="image" src="https://github.com/user-attachments/assets/98b58869-4f7f-4799-930d-1ca6aec39b81" />
<br/>
        <sub><b>강민서</b></sub>
      </a><br/>
      <sub>Team Leader</sub><br/>
      <sub>Backend, Engine</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/">
        <img width="177" height="236" alt="image" src="https://github.com/user-attachments/assets/ef19a235-e26b-4eca-8b38-22da216f0450" />
<br/>
        <sub><b>김강현</b></sub>
      </a><br/>
      <sub>Team Member</sub><br/>
      <sub>Backend</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/">
        <img width="413" height="531" alt="image" src="https://github.com/user-attachments/assets/a6c5bf21-49a6-4b07-ad1d-035b208c30a6" />
<br/>
        <sub><b>선호윤</b></sub>
      </a><br/>
      <sub>Team Member</sub><br/>
      <sub>Frontend</sub>
    </td>
    <td align="center" width="150">
      <a href="https://github.com/">
        <img width="413" height="531" alt="image" src="https://github.com/user-attachments/assets/67ca2b83-b62f-41a5-8c9f-126c461ed562" />
<br/>
        <sub><b>이주원</b></sub>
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
