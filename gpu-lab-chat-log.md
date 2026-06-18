# GPU Lab 서버 구성 — Chat Log

**날짜:** 2026-06-18 ~ 2026-06-19
**세션:** `/grill-me` — Dell R740xd GPU 서버 환경 구성

---

## Q1 — OS 선택
**Claude:** 베어메탈 OS는 무엇으로 할 건가요? (Proxmox vs Ubuntu Server 24.04 베어메탈)
> **추천:** Ubuntu Server 24.04 LTS 베어메탈

**사용자:** Ubuntu 24.04 설치됨. clean OS 상태임.

---

## Q2 — NVIDIA 드라이버 설치 방식
**Claude:** `ubuntu-drivers` vs NVIDIA `.run` vs CUDA 레포 방식 중 어떤 걸 선호하시나요?
> **추천:** NVIDIA CUDA 레포 방식

**사용자:** nvidia driver 설치했음.

---

## Q3 — A100 2장을 3명에게 할당 방식
**Claude:** MIG vs Time-slicing vs 1:1 바인딩
> **추천:** MIG 파티셔닝

**사용자:** 일단 MIG 없이

---

## Q4 — MIG 없이 GPU 할당
**Claude:** 독점 2명 + CPU 1명 vs Time-sharing vs 우선순위
> **추천:** Time-sharing

**사용자:** time sharing

---

## Q5 — "Dockhand" 정체 확인
**Claude:** Portainer vs 커스텀 도구 vs 일반적 표현
**사용자:** https://github.com/Finsys/dockhand

**Claude:** (WebFetch) 확인 — 오픈소스 Docker 웹 관리 도구.

---

## Q6 — Docker 컨테이너 런타임 구성
**Claude:** Docker CE + nvidia-container-toolkit vs 단독 Docker
> **추천:** Docker CE + nvidia-container-toolkit

**사용자:** 현재는 docker ce 설치까지 했음

---

## Q7 — nvidia-container-toolkit 설치 여부
**Claude:** 설치 명령어 제시. 설치하셨나요?
**사용자:** 아직 안했음

---

## Q8 — code-server 접근 방식
**Claude:** 각자 다른 포트 vs 리버스 프록시 vs Dockhand 내장 프록시
> **추천:** 포트 기반 (8081, 8082, 8083)

**사용자:** 포트 방식

---

## Q9 — Shared storage 방식
**Claude:** 호스트 바인드 마운트 vs NFS vs Samba vs MinIO
> **추천:** 호스트 디렉토리 바인드 마운트

**사용자:** 일단 `/mnt/shared` 할게

---

## Q10 — code-server 이미지
**Claude:** 공식 codercom/code-server vs nvidia/cuda 기반 커스텀 vs linuxserver/code-server
> **추천:** `nvidia/cuda:12.6-runtime-ubuntu24.04` 기반 커스텀 Dockerfile

**사용자:** y (수락)

---

## Q11 — Docker Compose GPU 할당 문법
**Claude:** `deploy.resources.reservations.devices` vs 구형 `runtime: nvidia`
> **추천:** 최신 spec `deploy.resources.reservations.devices`

**사용자:** 첫번째로 하고. code-server 컨테이너 중에 gpu 없이 marimo 실행되는 컨테이너도 dockhand에 기본 추천 docker compose로 보여주고 싶음.

---

## Q12 — Marimo 실행 방식
**Claude:** code-server 안에서 vs 별도 컨테이너 vs 둘 다
> **추천:** Marimo 별도 컨테이너 + GPU 없는 code-server

**사용자:** 정정. gpu 달린 code-server 2개. gpu 달린 marimo 서버 1개.

---

## Q13 — Marimo 인증
**Claude:** 인증 없음 vs 내장 토큰 vs nginx basic auth vs Dockhand 인증 프록시
> **추천:** 인증 없음 또는 nginx basic auth

**사용자:** 인증 없음

---

## Q14 — 공유 스토리지 권한 모델
**Claude:** 공유 그룹 + 하위 디렉토리 분리
> **추천:** 공유 그룹 + 하위 디렉토리 분리. `chmod 2770`

**사용자:** common과 user1 디렉토리를 3명이 모두 접근할 수 있는 방식인가요?

**Claude:** 아니었다. 완전 평평한 공유를 원하면 user 분리 불필요. `/mnt/shared/` 전체를 gpushare 그룹으로 3명 RW.

---

## Q14a — `/mnt/shared` 대체 명칭
**Claude:** workspace / lab / artifacts / forge 추천. `workspace`는 개인 공간 의미라 부적합.
> **추천:** `/mnt/lab`

**사용자:** `/mnt/shared` 만들고 3명이 모두 접근할 수 있게 하고. 사용자간 협의를 통해 user1이나 shared 같은 하위 폴더를 정의해서 사용하기로.

---

## Q15 — Compose 서비스 구조 확인
**Claude:** 5개 서비스 구조 제시. Dockhand도 같은 compose에 포함 + docker socket 마운트.
**사용자:** 추천: 같은 compose에 포함 + docker socket 마운트. 표에서 몇번째 선택인가요.

**Claude:** 첫 번째.

---

## Q16 — Dockhand 포트
**Claude:** 9000 추천
**사용자:** 9000

---

## Q16a — Dockhand UI에서 compose 실행 가능 여부
**Claude:** (WebFetch) Dockhand는 compose 배포/시작/중지, YAML 편집, Git 연동, 스택 그래프 에디터 모두 웹 UI에서 지원.

---

## Q17 — Dockhand 포트 확정
**사용자:** 9000 확정.

---

## Q18 — Docker 네트워크
**Claude:** 기본 compose 네트워크 vs 커스텀 브릿지 vs host 네트워크
> **추천:** 기본 compose 네트워크

**사용자:** y

---

## Q19 — 재시작 정책
**Claude:** `restart: always` vs `unless-stopped` vs 수동
> **추천:** `unless-stopped`

**사용자:** y

---

## Q20 — code-server access 인증
**Claude:** 단일 패스워드 vs 각자 다른 패스워드 vs 인증 없음
> **추천:** 각자 다른 패스워드

**사용자:** 패스워드는 어느 시점에 정의하나요? 컨테이너 실행 시점?

**Claude:** 네, compose 파일에 `PASSWORD` 환경변수로 정의. `.env` 파일 방식 추천.

**사용자:** .env 방식

---

## Q21 — 리소스 제한
**Claude:** 제한 없음 vs 메모리만 소프트 vs CPU+메모리 엄격
> **추천:** `mem_limit: 64g`

**사용자:** 제한이 없다가 제한을 부여하고 싶으면 컨테이너 재시작이 필요한가요?

**Claude:** 네, `mem_limit`은 컨테이너 생성 시점에만 적용 가능.

---

## Q22 — 리소스 제한 시점
**Claude:** 일단 제한 없이 vs 처음부터 포함?
**사용자:** 메모리만 소프트 제한

**Claude:** 서버 RAM은 얼마인가요?

**사용자:** 1.5TB

**Claude:** `mem_limit: 500g` 추천

**사용자:** 64gb. 컨테이너 3개 외에 vllm 서빙 컨테이너 추가 실행 예정임.

---

## Q23 — Dockerfile 관리 위치
**Claude:** `/opt/gpu-lab/` vs `~/$USER/` vs `/mnt/shared/config/`
> **추천:** `/opt/gpu-lab/`

**사용자:** dockerfile은 용량이 큰가요?

**Claude:** Dockerfile 자체는 몇 KB. 이미지가 8-12GB. 이미지는 `/var/lib/docker`에 저장.

**사용자:** `/mnt/shared/dockerfiles/`

---

## Q24 — 이미지 빌드 방식
**Claude:** 로컬 빌드 vs 프라이빗 레지스트리
> **추천:** 로컬 빌드

**사용자:** 로컬 빌드 방식으로 이미지 버전 관리하는 best practice 설명

**Claude:** 날짜 태그 + latest → compose는 latest만 바라봄 → Dockerfile은 git으로 추적 → 실패 시 롤백은 날짜 태그로.

---

## Q24a — Dockhand에서 이미지 빌드 지원 여부
**Claude:** (WebFetch) Dockhand는 이미지 관찰/정리 지원. 빌드/태깅은 미지원.

---

## Q25 — 전체 계획 확정
**Claude:** 25개 항목 표로 정리. 추가/수정 있나?

**사용자:** 날짜 태그 + latest → compose는 latest만 바라봄 → Dockerfile은 git으로 추적 → 실패 시 롤백은 날짜 태그로. 이건 어떻게 구현하나요? 사람이 기억하고 알아서 실행해야 하나요?

**Claude:** `build.sh` 스크립트로 자동화. 내용 제시.

**사용자:** y

---

## Q26 — vLLM GPU 할당
**Claude:** 항상 켜짐 vs 필요할 때만 vs 특정 GPU 고정
**사용자:** 3번. vllm은 local llm 서빙용

---

## Q27 — vLLM 모델
**Claude:** 어떤 모델인가요?
**사용자:** gemma 4

**Claude:** 몇 B 파라미터인가요? (GPU 메모리 요구량 확인)

**사용자:** llm 모델은 나중에 정할게.

---

## Q28 — vLLM compose 포함 여부
**Claude:** 같은 compose vs 별도 compose

**사용자:** compose 파일을 분리하면 dockhand에서 안 보이나요?

**Claude:** (WebFetch) 문서상 불확실. Docker 레이블 기반이면 보일 가능성 높음. 실용적 접근: 처음엔 한 파일로, 나중에 분리 테스트.

**사용자:** compose 파일 분리해서 테스트

**Claude:** 3-way 분리 (dev / vLLM / dockhand) 제안.

**사용자:** 비교할 수 있는 대안 구조를 설명해줘.

**Claude:** A(3-way) vs B(2-way) vs C(4-way) 비교표.

---

## Q28a — code-server-2 에러 시나리오 비교
**Claude:** 단일 컨테이너 재시작은 셋 다 안전. 실수로 `down` 시나리오에서 차이 발생.

**사용자:** docker compose 내에 컨테이너 1 2 3이 포함되어 있어도 컨테이너2만 재시작하는 것이 가능한가요?

**Claude:** 네, `restart <service-name>`으로 100% 가능.

**사용자:** a

---

## Q29 — vLLM 포트
**Claude:** 8000 (vLLM 기본값)
**사용자:** y

---

## Q30 — GPU 분리 설정 방식
**Claude:** Env-only vs Device ID vs 둘 다

**사용자:** 비교할 다른 대안을 만들어서 비교 설명.

**Claude:** 상세 비교표 제공. Env-only 추천.

**사용자:** 1

---

## Q31 — vLLM 이미지
**Claude:** 공식 `vllm/vllm-openai` vs 커스텀 Dockerfile vs 직접 설치
> **추천:** 공식 이미지

**사용자:** vllm 이미지는 나중에 정할게.

---

## Q32 — dev ↔ vLLM 네트워크 연결
**Claude:** 호스트 네트워크 vs 공통 외부 네트워크 vs 신경 안 씀
> **추천:** 신경 안 씀 + `host.docker.internal`

**사용자:** y

---

## Q33 — ML 도구 포함 범위
**Claude:** 최소 베이스 vs 필수 ML 스택 vs requirements.txt 분리
> **추천:** 최소 베이스 + requirements.txt

**사용자:** y

---

## 종료
**사용자:** 보고서로 저장해줘. chat log 저장해줘. 수고했어.

**Claude:** `gpu-lab-report.md` 저장 완료.

**사용자:** 보고서를 html 버전으로 저장해줘.

**Claude:** `gpu-lab-report.html` 저장 완료.

---

## 최종 결정 요약

| # | 항목 | 결정 |
|---|---|---|
| 1 | OS | Ubuntu 24.04 ✅ |
| 2 | NVIDIA 드라이버 | 설치됨 ✅ |
| 3 | Docker CE | 설치됨 ✅ |
| 4 | NVIDIA Container Toolkit | 설치 필요 |
| 5 | GPU 할당 | Time-sharing, `CUDA_VISIBLE_DEVICES=0`(dev) / `=1`(vLLM) |
| 6 | GPU 0 | code-server ×2 + Marimo ×1 |
| 7 | GPU 1 | vLLM 전용 |
| 8 | Docker 관리 | Dockhand, 포트 9000 |
| 9 | code-server | :8081, :8082, `.env` 패스워드 |
| 10 | Marimo | :8083, 인증 없음 |
| 11 | vLLM | :8000, 이미지/모델 나중 결정 |
| 12 | Compose 분리 | 3-way: dev / vllm / dockhand |
| 13 | 네트워크 | 기본 compose + `host.docker.internal` |
| 14 | 재시작 | `unless-stopped` |
| 15 | 메모리 제한 | 컨테이너당 `64g` |
| 16 | 이미지 | `nvidia/cuda:12.6-runtime-ubuntu24.04` + 로컬 빌드 |
| 17 | 버전 관리 | `build.sh` (날짜 태그 + latest), Dockerfile git 추적 |
| 18 | ML 도구 | 최소 베이스 + requirements.txt |
| 19 | 공유 스토리지 | `/mnt/shared/`, `gpushare` 그룹, 3명 RW |
| 20 | 설정 위치 | `/mnt/shared/dockerfiles/` |
