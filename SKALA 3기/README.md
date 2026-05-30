# SKALA 3기 주제별 GitHub 후보 매핑

작성일: 2026-05-31

## 결론

공개 GitHub 기준으로 바로 더 볼 만한 후보는 있다. 다만 주제명 그대로 공개된 레포는 많지 않고, 조직/레포 묶음과 README/코드 구조로 역매핑해야 한다.

확정도가 높은 순서는 다음과 같다.

| 우선순위 | 주제 | 후보 레포 | 판단 |
|---:|---|---|---|
| 1 | 산업 안전 보건 관리비 집행 증빙 AI 자동 적정성 검토 | `SKALA-TEAM5/*` | 확정 |
| 2 | Peer 동향 모니터링 에이전트 | `SKALA-AXis/*` | 강함 |
| 3 | 금융 이벤트 회사 영향도 분석 | `SKALA-AXis/*` | 후보 강함 |
| 4 | Cloud Resource Monitoring Advisor AI | `skala-final-project/demo-ui`, `skala-final-project/finops-advisor-templates` | 후보 강함 |
| 5 | 사내 지식 검색/RAG 에이전트 | `skala-final-project-team7/*` | 목록 외 후보 |
| 6 | 공정/설비 모니터링·재스케줄링 | `skala-chip-team/backend` | 목록 외 또는 약한 후보 |
| 7 | 특허 검토/추천 워크플로 | `SKALA-11st-Team/PatentFlow_*` | 목록 외 후보 |

## 후보 상세

### 1. SKALA-TEAM5

- URL: https://github.com/SKALA-TEAM5
- 관련 주제: `산업 안전 보건 관리비 집행 증빙 AI 자동 적정성 검토`
- 확신도: 높음
- 근거:
  - 조직 프로필 README에 `산업안전관리비 집행 증빙 AI 자동 적정성 검토`가 직접 명시되어 있음.
  - `backend`, `frontend`, `fastapi`, `vision`, `batch`, `qdrant`, `deploy`, `db` 등 서비스가 분리되어 있음.
  - 이미 `backend`는 별도 README 스타일 분석 완료.

### 2. SKALA-AXis

- URL: https://github.com/SKALA-AXis
- 주요 레포:
  - https://github.com/SKALA-AXis/axis-infra
  - https://github.com/SKALA-AXis/axis-backend
  - https://github.com/SKALA-AXis/axis-ai
  - https://github.com/SKALA-AXis/axis-frontend
- 관련 주제:
  - `Peer 동향 모니터링 에이전트`
  - `금융 이벤트 회사 영향도 분석` 후보
- 확신도: 높음/중간
- 근거:
  - `axis-infra` README 첫 문장: Peer사인 삼성SDS, LG CNS, 현대오토에버, 포스코DX의 전략적 변화를 24/7 자동 감지하고 SK AX 관점의 시사점 초안을 제공하는 AI 브리핑 시스템.
  - 뉴스, 공시, 채용공고를 자동 수집.
  - LangGraph 기반 AI 파이프라인이 동향 카드를 생성.
  - 이메일/Slack 브리핑 구조가 있음.
  - backend API에 `/api/peers`, `/api/search`, `/api/pipeline/trigger` 등 Peer/검색/파이프라인 기능이 보임.

### 3. skala-final-project

- URL: https://github.com/skala-final-project
- 주요 레포:
  - https://github.com/skala-final-project/demo-ui
  - https://github.com/skala-final-project/finops-advisor-templates
- 관련 주제: `Cloud Resource Monitoring Advisor AI`
- 확신도: 중간 이상
- 근거:
  - `demo-ui`는 자연어로 인프라를 요청하면 AWS 구성도, 예상 월 비용, 리스크, Terraform 초안을 보여주는 UI.
  - 예시 프롬프트: `인사 시스템 만들어줘`, `AI 챗봇 만들어줘`, `데이터 파이프라인 분석 환경 만들어줘`.
  - 리스크 예시: DB public subnet, S3 암호화 누락, Bedrock 비용 알람 누락.
  - `finops-advisor-templates` 설명은 `iam cloudformation template`.
- 해석:
  - 이름은 FinOps/Cloud Resource Advisor 계열이고, 실제 UI는 클라우드 리소스 구성과 비용/리스크 조언에 초점.

### 4. skala-final-project-team7

- URL: https://github.com/skala-final-project-team7
- 주요 레포:
  - `frontend`
  - `backend-template`
  - `infra`
  - `rag`
  - `ingestion`
  - `ai-agent`
- 관련 주제: 제공된 12개 목록과 직접 일치하지 않음. 별도 `사내 지식 검색/RAG 서비스` 후보.
- 확신도: 목록 외 후보
- 근거:
  - `ai-agent/docs/architecture.md`에 Confluence 등 사내 문서 기반 RAG 지식 검색 서비스라고 명시.
  - Frontend, API Gateway/BFF, Backend, RAG Pipeline, AI Agent, Ingestion Worker, Sync Worker, MySQL, MongoDB, Vector DB, RabbitMQ 구조.
  - 권한 기반 검색, 출처 기반 답변, 문서 변경 동기화가 핵심.

### 5. skala-chip-team

- URL: https://github.com/skala-chip-team/backend
- 관련 주제: 제공 목록과 직접 일치하지 않음. `My Sunny AI 일일 점검 자동화` 또는 운영 모니터링 계열과 약하게만 연결 가능.
- 확신도: 낮음
- 근거:
  - README 기준 `사내 공정 대시보드 백엔드`.
  - 코드 구조는 공정/설비 상태 모니터링, 지연 위험, 큐, 일정, 재스케줄링 중심.
  - AI/일일 점검/Sunny 직접 증거는 아직 없음.

### 6. SKALA-11st-Team / PatentFlow

- URL:
  - https://github.com/SKALA-11st-Team/PatentFlow_BE
  - https://github.com/SKALA-11st-Team/PatentFlow_FE
- 관련 주제: 제공된 12개 목록과 직접 일치하지 않음.
- 확신도: 목록 외 후보
- 근거:
  - 특허 검토 워크플로 MVP.
  - SK AX 특허 메타데이터, AI 추천/리포트 스냅샷, KIPRIS/Google Patents 조회.

## 아직 못 찾은 주제

아래는 주제명/영문 키워드/일부 한글 키워드로 공개 GitHub 검색을 했지만, 직접 대응되는 공개 레포가 아직 확인되지 않았다.

- AI 테스트 시나리오/데이터 생성
- AI 기반 테스트 자동화
- 입찰 담합 탐지 시스템
- 네트워크 운영 자동화 시스템
- 월 재무 AI CFO / 비율 분석을 통한 기업 건강 체크
- 회의체 운영 에이전트
- My Sunny AI 일일 점검 자동화
- 테스트 케이스 생성 AI for Swing

## 다음 분석 우선순위

1. `SKALA-AXis/*`
   - TEAM5 다음으로 가장 완성도가 높고, 여러 서비스가 분리되어 있어 분석 가치가 큼.
   - Peer 모니터링/금융 이벤트 영향도 분석 주제와 경쟁 분석 포인트가 많음.

2. `skala-final-project/demo-ui`
   - Cloud Resource Advisor 계열로 보이며, UI 코드만으로도 제품 콘셉트가 명확함.
   - 리소스 추천, 비용 추정, 리스크 검토, Terraform 생성 흐름을 볼 수 있음.

3. `skala-final-project-team7/*`
   - 12개 목록에는 없지만, RAG/사내 지식검색/권한 기반 검색이라는 좋은 비교 대상.

4. `skala-chip-team/backend`
   - 공정/설비 운영 모니터링 계열. 12개 주제와 직접 매칭은 약하지만 운영 자동화/모니터링 관점에서 참고 가능.

