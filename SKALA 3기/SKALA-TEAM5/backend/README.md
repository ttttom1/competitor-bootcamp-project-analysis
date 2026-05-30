# SKALA TEAM5 Backend 분석 README

created: 2026-05-31
source: https://github.com/SKALA-TEAM5/backend
target-file: https://github.com/SKALA-TEAM5/backend/blob/main/src/main/java/com/skala/backend/agent/domain/AgentLogStatusConverter.java
tags: #skala #github #backend #springboot #ai-agent #safety

## 한 줄 요약

`SKALA-TEAM5/backend`는 산업안전관리비 집행 내역과 증빙 자료를 관리하고, AI 에이전트로 사용내역서 OCR/항목 분류/증빙 적정성 검증을 자동화하는 Spring Boot 백엔드다.

## 프로젝트가 해결하려는 문제

건설/산업 현장에서 산업안전관리비를 집행할 때는 사용내역서, 영수증, 세금계산서, 현장 사진, 작업일지, 교육 확인서 같은 여러 증빙을 맞춰 제출해야 한다. 이 프로젝트는 그 과정을 다음처럼 시스템화한다.

- 프로젝트별 계약, 공사 기간, 예산, 담당자를 관리한다.
- 월별 또는 회차별 사용내역서를 등록하고 상태를 관리한다.
- 증빙 파일을 업로드하고 사용내역서 상세 항목과 연결한다.
- AI 에이전트가 사용내역서를 분석해 항목을 추출/분류한다.
- AI 에이전트가 금액, 날짜, 서류 충족 여부, 사진 판독 여부, 법령 위반 가능성을 검증한다.
- 문제가 있으면 경고 목록과 조치 요청으로 후속 보완을 관리한다.

## 주요 기능

### 1. 인증/권한

- JWT 기반 인증
- Refresh Token 관리
- 쿠키 기반 인증 설정
- 역할 코드 기반 접근 제어
  - `system_admin`
  - `admin`
  - `user`
  - `agent`

관련 패키지:
- `auth`
- `user`
- `global.config.SecurityConfig`

### 2. 프로젝트 관리

프로젝트 목록, 상세, 생성, 수정, 삭제 API를 제공한다.

관리 대상:
- 프로젝트명
- 계약번호
- 공사 기간
- 예산
- 진행률
- 상태
- 담당자 배정

주요 API:
- `GET /projects`
- `POST /projects`
- `GET /projects/{projectId}`
- `PATCH /projects/{projectId}`
- `DELETE /projects/{projectId}`
- `GET /projects/{projectId}/assignees`
- `PUT /projects/{projectId}/assignees`

관련 패키지:
- `project`

### 3. 사용내역서 관리

프로젝트별 사용내역서를 조회하고 제출/보완요청/최종승인 상태를 관리한다.

주요 API:
- `GET /projects/{projectId}/usage-statements/latest`
- `GET /projects/{projectId}/usage-statements`
- `GET /projects/{projectId}/usage-statements/by-month`
- `GET /projects/{projectId}/usage-statements/{usageStatementId}`
- `PATCH /projects/{projectId}/usage-statements/{usageStatementId}/submit`
- `PATCH /projects/{projectId}/usage-statements/{usageStatementId}/request-supplement`
- `PATCH /projects/{projectId}/usage-statements/{usageStatementId}/complete-review`

관련 패키지:
- `usage`

### 4. 증빙 파일 관리

프로젝트별 증빙 파일을 업로드, 조회, 미리보기, 다운로드, 삭제한다.

지원 증빙 유형 예시:
- 영수증
- 세금계산서
- 거래명세서
- 현장 사진
- 착용 사진
- 작업 사진
- 작업일지
- 교육 확인서
- 이체 확인증
- 건강검진 결과/계약서
- 기술지도 계약서/보고서/사진
- 사용내역서
- 구매 상세
- 기타 문서

주요 API:
- `GET /projects/{projectId}/files`
- `POST /projects/{projectId}/files`
- `GET /projects/{projectId}/files/{fileId}/download`
- `GET /projects/{projectId}/files/{fileId}/preview`
- `DELETE /projects/{projectId}/files/{fileId}`

파일 저장:
- MinIO 사용

관련 패키지:
- `file`
- `global.config.MinioConfig`

### 5. 사용내역 항목과 증빙 연결

사용내역서 상세 항목과 증빙 파일을 연결하거나 이동/삭제한다.

주요 API:
- `POST /projects/{projectId}/usage-statement-items/{itemId}/evidence-files`
- `PATCH /projects/{projectId}/evidence-file-links/{linkId}`
- `DELETE /projects/{projectId}/evidence-file-links/{linkId}`
- `GET /projects/{projectId}/usage-statement-items/{itemId}/evidence-files`
- `GET /projects/{projectId}/usage-statement-items/{itemId}/evidence-requirements`

관련 패키지:
- `evidence`

### 6. AI 에이전트 연동

Spring Boot 백엔드는 직접 AI 모델을 실행하지 않고, 별도 FastAPI 서비스에 작업을 위임한다.

FastAPI 호출 경로:
- `POST /api/v1/orchestrator/usage-statements/parse`
- `POST /api/v1/orchestrator/usage-statements/classify`
- `POST /api/v1/orchestrator/usage-statements/evidence`

백엔드 API:
- `POST /projects/{projectId}/agents/parse`
- `POST /projects/{projectId}/agents/classify`
- `POST /projects/{projectId}/agents/validate`
- `GET /projects/{projectId}/agents/logs`
- `GET /projects/{projectId}/agents/warnings`

에이전트 역할:
- `classi`: 사용내역 항목 분류
- `safety-doc`: 필요 서류 충족 여부 검증
- `link`: 파일과 항목의 금액/날짜 일치 검증
- `vision`: 이미지/사진 판독 및 안전시설 확인
- `legal`: 카테고리 법령 위반 가능성 검토

관련 패키지:
- `agent`
- `agent.client.FastApiAgentClient`
- `agent.service.AgentService`
- `agent.service.AgentLogService`

### 7. 에이전트 로그와 경고

AI 실행 상태와 검증 결과를 `agent_logs`로 관리한다.

상태 예시:
- `pending`
- `running`
- `success`
- `failed`

경고 판단 기준:
- 특정 사용내역 항목에서 문제가 발견됨
- 에이전트 실행 자체가 실패함
- `details` JSON에 사람이 읽을 수 있는 사유가 저장됨

사용자가 준 파일 `AgentLogStatusConverter.java`는 DB 문자열 코드와 Java enum `AgentLogStatus`를 변환하는 JPA AttributeConverter다. 즉, 에이전트 실행 상태를 DB에는 코드 문자열로 저장하고, 애플리케이션에서는 enum으로 다루게 해주는 얇은 변환 계층이다.

```java
@Converter(autoApply = true)
public class AgentLogStatusConverter implements AttributeConverter<AgentLogStatus, String> {
    @Override
    public String convertToDatabaseColumn(AgentLogStatus attribute) {
        return attribute == null ? null : attribute.getCode();
    }

    @Override
    public AgentLogStatus convertToEntityAttribute(String dbData) {
        return dbData == null ? null : AgentLogStatus.from(dbData);
    }
}
```

## 기술 스택

- Java 21
- Spring Boot 3.5.14
- Spring Web
- Spring Security
- Spring Data JPA
- PostgreSQL
- MinIO
- JWT
- Springdoc OpenAPI/Swagger
- Lombok
- Gradle
- Kubernetes 배포 매니페스트
- 외부 FastAPI AI 오케스트레이터 연동

## 아키텍처 추정

```text
Frontend
  |
  | Cookie/JWT
  v
Spring Boot Backend
  |
  |-- PostgreSQL
  |     - users
  |     - projects
  |     - usage_statements
  |     - usage_statement_items
  |     - project_files
  |     - evidence_file_links
  |     - evidence_requirements
  |     - agent_logs
  |
  |-- MinIO
  |     - 증빙 파일 원본 저장
  |
  `-- FastAPI AI Service
        - OCR/parse
        - item classification
        - evidence validation
        - vision/legal/safety-doc/link agents
```

## 주요 도메인 패키지

```text
com.skala.backend
├── action      # 보완/조치 요청
├── agent       # AI 실행, 로그, 경고
├── auth        # 로그인, JWT, refresh token
├── evidence    # 증빙 요구사항, 파일-항목 연결, 아카이브
├── file        # 프로젝트 파일 업로드/다운로드/미리보기
├── project     # 프로젝트와 담당자
├── usage       # 사용내역서와 상세 항목
├── user        # 사용자와 역할
└── global      # 공통 응답, 예외, 보안, OpenAPI, MinIO 설정
```

## 로컬 실행 개요

README 기준 로컬 실행은 Kubernetes의 공용 PostgreSQL/MinIO에 port-forward로 붙는 방식을 안내한다.

```bash
kubectl port-forward svc/team5-postgres 5433:5432 -n skala3-finalproj-class2-team5
kubectl port-forward svc/team5-minio 9000:9000 -n skala3-finalproj-class2-team5
cp .env.example .env
set -a
source .env
set +a
./gradlew bootRun
```

주요 환경변수:

```text
BACKEND_PORT=8000
POSTGRES_HOST=localhost
POSTGRES_PORT=5433
POSTGRES_DB=safety
APP_MINIO_ENDPOINT=http://localhost:9000
APP_MINIO_BUCKET=safety-files
APP_FASTAPI_BASE_URL=http://localhost:8001
APP_CORS_ALLOWED_ORIGINS=http://localhost:3000
```

## 배포

Kubernetes 매니페스트가 포함되어 있다.

- `k8s/backend-configmap.yaml`
- `k8s/backend-deployment.yaml`
- `k8s/backend-service.yaml`
- `k8s/kustomization.yaml`

운영 Pod에서는 내부 서비스 이름을 사용한다.

```text
POSTGRES_HOST=team5-postgres
APP_MINIO_ENDPOINT=http://team5-minio:9000
APP_FASTAPI_BASE_URL=http://team5-fastapi:8001
```

비밀번호, JWT secret, MinIO key는 Kubernetes Secret으로 관리한다.

## 이 프로젝트에서 참고할 만한 점

- AI 기능을 Spring Boot 내부에 넣지 않고 FastAPI AI 오케스트레이터로 분리했다.
- 백엔드는 도메인 상태, 권한, 파일, DB 정합성, API 계약을 담당한다.
- AI 실행은 비동기성에 가까운 요청/로그 조회 패턴으로 설계되어 있다.
- OpenAPI annotation이 상세해서 프론트와 API 계약을 맞추기 좋다.
- 파일 저장은 DB가 아니라 MinIO로 분리했고, DB에는 파일 메타데이터/연결 정보만 저장하는 구조로 보인다.
- 프로젝트, 사용내역서, 증빙, 에이전트 로그가 명확한 bounded context로 나뉘어 있다.

## 면접/분석 관점 질문

- 왜 AI 모델 실행을 Spring Boot가 아니라 FastAPI에 분리했는가?
- 에이전트 실행 실패와 검증 실패를 어떻게 구분하는가?
- 증빙 파일과 사용내역 항목의 연결 정합성은 어디서 보장하는가?
- AI 검증 결과를 사람이 신뢰할 수 있게 만들기 위해 `details`나 경고 사유를 어떻게 설계했는가?
- 파일 업로드 후 AI 분석까지의 상태 전이는 어떻게 관리하는가?
- `AgentLogStatusConverter`처럼 enum-code 변환기를 둔 이유는 무엇인가?

