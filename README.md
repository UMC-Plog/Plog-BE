<div align="center">

# Plog Backend

**과정을 기록하고, 결과를 증명하다**

<img width="900" alt="Plog - 과정을 기록하고, 결과를 증명하다" src="./docs/images/readme/cover.png" />

</div>

## 🔗 링크

| 구분 | 링크 |
|---|---|
| 서비스 | https://www.umc-plog.site |
| API 문서 (Swagger) | https://api.umc-plog.site/swagger-ui/index.html |

## 목차

1. [프로젝트 소개](#1-프로젝트-소개)
2. [주요 기능](#2-주요-기능)
3. [인프라 구조도](#3-인프라-구조도)
4. [기술 스택](#4-기술-스택)
5. [Backend Team](#5-backend-team)
6. [로컬 실행](#6-로컬-실행)

---

## 1. 프로젝트 소개

<div align="center">

<img width="900" alt="Background - 열심히 했는데, 내 기여를 증명할 방법이 없다" src="./docs/images/readme/background.png" />

<img width="900" alt="Problem - 사용자들의 불편함과 인사이트" src="./docs/images/readme/problem.png" />

<img width="900" alt="Solution - 데이터 기반 협업 툴, PLOG" src="./docs/images/readme/solution.png" />

</div>

## 2. 주요 기능

<div align="center">

<img width="900" alt="Core Experience - 프로젝트 생성부터 리포트 발행까지" src="./docs/images/readme/core-experience.png" />

</div>

### 🔐 계정

- 이메일 인증 회원가입, 카카오·구글 소셜 로그인
- JWT 인증, 리프레시 토큰 회전
- 회원 탈퇴 유예 기간 7일

### 👥 프로젝트

- 프로젝트 생성, 초대 링크로 참여
- 팀원·설정 관리, 프로젝트 나가기

<div align="center">

<img width="900" alt="프로젝트 생성 및 협업 시작" src="./docs/images/readme/screen-project.png" />

</div>

### ✅ 업무카드

- 담당자·진행 상태·마감일 관리
- 산출물 첨부

<div align="center">

<img width="900" alt="업무카드 생성 및 진행상태 변경" src="./docs/images/readme/screen-workcard.png" />

</div>

### 💬 피드 · 채팅 · 외부 툴 연동

- 게시글·공지와 첨부파일
- STOMP WebSocket 실시간 채팅: 멘션, 읽음 처리, 첨부·썸네일
- GitHub · Figma · Notion · Google 활동 수집

<div align="center">

<img width="900" alt="피드, 채팅, 외부 툴을 활용한 협업 과정" src="./docs/images/readme/screen-collab.png" />

</div>

### 📝 동료 평가 · 자기 피드백

- 팀원 평가와 자기 피드백 작성
- 자기 피드백은 기여도 점수에 반영하지 않음

<div align="center">

<img width="900" alt="Peer Review와 자기 피드백" src="./docs/images/readme/screen-peer.png" />

</div>

### 📊 AI 기여도 리포트

점수는 코드가 계산하고, LLM은 설명을 씁니다.

`활동 수집 → 정제 → 임베딩 → 분류 → 점수 산출 → LLM 서술 → 발행`

- 최종 점수 가중치: 내부 활동 0.40 · 동료 평가 0.35 · 외부 툴 0.20 (있는 항목만으로 다시 정규화)
- 리포트는 비동기로 생성, 개인·팀 리포트 제공
- PDF 다운로드 지원

<div align="center">

<img width="900" alt="개인 기여도, 팀 기여도 리포트" src="./docs/images/readme/screen-report.png" />

</div>

### 🔔 알림

- FCM 푸시 알림, 알림 설정

## 3. 인프라 구조도

<div align="center">

<img width="900" alt="Plog BE 인프라 구조도" src="./docs/images/readme/architecture.png" />

</div>

## 4. 기술 스택

| 구분 | 스택 |
|---|---|
| Language · Framework | ![Java](https://img.shields.io/badge/Java_21-007396?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.5-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white) |
| Database | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white) |
| Infra | ![AWS](https://img.shields.io/badge/AWS_EC2_·_RDS_·_S3_·_Lambda-232F3E?style=flat-square) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) |
| CI/CD · Monitoring | ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana_Cloud-F46800?style=flat-square&logo=grafana&logoColor=white) |
| AI · 알림 | ![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![FCM](https://img.shields.io/badge/FCM-DD2C00?style=flat-square&logo=firebase&logoColor=white) |

## 5. Backend Team

| 이름 | 담당                              |
|:-:|---------------------------------|
| **이창훈** | 인프라, 회원가입 및 로그인, 마이 페이지         |
| **이송민** | 실시간 채팅, 업무카드 등록 및 관리, 리포트 파이프라인 |
| **유상완** | 외부 툴 연동 상태 표시 및 관리, 메인 대시보드     |
| **구현모** | 프로젝트 피드, FCM 알림                 |
| **김서희** | 팀원 평가, 자기 피드백, 프로젝트 상태 전환       |

## 6. 로컬 실행

> JDK 21, Docker

### ① DB 띄우기

```bash
docker run -d --name plog-db -p 5432:5432 \
  -e POSTGRES_DB=plog -e POSTGRES_USER=plog -e POSTGRES_PASSWORD=plog \
  postgres:16
```

### ② 환경변수 설정

```bash
export LOCAL_DB_URL=jdbc:postgresql://localhost:5432/plog
export LOCAL_DB_USERNAME=plog
export LOCAL_DB_PASSWORD=plog
export JWT_SECRET=local-only-secret-key-at-least-32-bytes
export MAIL_USERNAME=<gmail 주소>
export MAIL_PASSWORD=<gmail 앱 비밀번호>
export INVITE_TOKEN_ENCRYPTION_KEY_BASE64=$(openssl rand -base64 32)
export INVITE_BASE_URL=http://localhost:3000/invite
export REPORT_PDF_RENDER_BASE_URL=http://localhost:5173
```

### ③ 서버 실행

```bash
./gradlew bootRun
```

실행 후 Swagger UI: `http://localhost:8080/swagger-ui.html`

### ④ AI 연동 (선택)

LLM·임베딩은 기본이 Stub이라 API 키 없이도 실행됩니다. 실제 호출이 필요하면 설정하세요.

```bash
export LLM_PROVIDER=gemini
export GEMINI_API_KEY=<API 키>
```

### 테스트

```bash
./gradlew test    # Docker 필요
```

E2E 테스트는 [`api-tests/README.md`](api-tests/README.md) 참고
