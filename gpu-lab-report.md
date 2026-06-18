# GPU Lab 서버 구성 — Grill 결과 보고서

**일시:** 2026-06-19
**서버:** Dell R740xd, NVIDIA A100 80GB ×2 (PCIe)
**인원:** 개발자 3명

---

## 최종 아키텍처

```
Dell R740xd / Ubuntu 24.04
│
├─ Docker CE + nvidia-container-toolkit
│
├─ GPU 0 ─── code-server-1  (:8081)  ─┐
│            code-server-2  (:8082)   ├─ time-sharing
│            marimo         (:8083)  ─┘
│
├─ GPU 1 ─── vLLM           (:8000)  (전용, 격리)
│
├─ Dockhand                  (:9000)  (관리 UI + docker socket)
│
└─ /mnt/shared/              (공유 스토리지, gpushare 그룹)
    ├── dockerfiles/
    │   ├── Dockerfile
    │   ├── compose-dev.yml
    │   ├── compose-vllm.yml
    │   ├── compose-dockhand.yml
    │   ├── .env
    │   ├── build.sh
    │   └── .gitignore
    ├── user1/  (필요 시)
    ├── user2/  (필요 시)
    └── common/ (필요 시)
```

---

## 결정 사항 요약

| # | 항목 | 결정 |
|---|---|---|
| 1 | OS | Ubuntu 24.04 ✅ |
| 2 | NVIDIA 드라이버 | 설치됨 ✅ |
| 3 | Docker CE | 설치됨 ✅ |
| 4 | NVIDIA Container Toolkit | **설치 필요** |
| 5 | GPU 할당 방식 | Time-sharing, `CUDA_VISIBLE_DEVICES`로 제한 |
| 6 | GPU 0 | code-server ×2 + Marimo ×1 (time-sharing) |
| 7 | GPU 1 | vLLM 전용 (격리) |
| 8 | Docker 관리 | Dockhand (Finsys/dockhand), 포트 9000, docker socket 마운트 |
| 9 | code-server 인증 | `.env` 파일로 개별 패스워드 설정 |
| 10 | code-server 포트 | `:8081`, `:8082` |
| 11 | Marimo | `:8083`, 인증 없음 |
| 12 | vLLM | `:8000`, 이미지·모델은 나중 결정 |
| 13 | Compose 파일 분리 | A: 3-way (`compose-dev.yml` / `compose-vllm.yml` / `compose-dockhand.yml`) |
| 14 | 네트워크 | 기본 compose 네트워크, 필요 시 `host.docker.internal` |
| 15 | 재시작 정책 | `unless-stopped` |
| 16 | 메모리 제한 | 컨테이너당 `mem_limit: 64g` |
| 17 | 컨테이너 이미지 | `nvidia/cuda:12.6-runtime-ubuntu24.04` 기반 커스텀 Dockerfile |
| 18 | 빌드 방식 | 로컬 빌드 + `build.sh` 스크립트 (날짜 태그 → 성공 시 latest) |
| 19 | 이미지 버전 관리 | 날짜 태그 + latest, Dockerfile git 추적, Dockhand로 관찰/정리 |
| 20 | ML 도구 | 최소 베이스, 필요 시 requirements.txt 추가 |
| 21 | 공유 스토리지 | `/mnt/shared/`, 그룹 `gpushare`, 3명 모두 RW |
| 22 | vLLM ↔ dev 연결 | 호스트 포트로 `host.docker.internal:8000` |
| 23 | Dockhand 포트 | 9000 |

---

## Compose 파일 구조

### compose-dev.yml
- code-server-1 (CUDA_VISIBLE_DEVICES=0, :8081, mem_limit: 64g)
- code-server-2 (CUDA_VISIBLE_DEVICES=0, :8082, mem_limit: 64g)
- marimo (CUDA_VISIBLE_DEVICES=0, :8083, mem_limit: 64g)
- 공통 `/mnt/shared` 마운트

### compose-vllm.yml
- vLLM (CUDA_VISIBLE_DEVICES=1, :8000, mem_limit: 64g)

### compose-dockhand.yml
- Dockhand (:9000, `/var/run/docker.sock` 마운트)

---

## 빌드 스크립트 (`build.sh`)

```bash
#!/bin/bash
set -euo pipefail
IMAGE="gpu-lab-code-server"
DATE_TAG="$(date +%Y-%m-%d)"
echo "🔨 Building ${IMAGE}:${DATE_TAG} ..."
docker build -t "${IMAGE}:${DATE_TAG}" .
echo "✅ Tagging as latest ..."
docker tag "${IMAGE}:${DATE_TAG}" "${IMAGE}:latest"
echo "🏷️  Available tags:"
docker images "${IMAGE}" --format '{{.Tag}}' | head -10
echo "🚀 To deploy: docker compose -f compose-dev.yml up -d"
```

---

## 다음 단계

1. NVIDIA Container Toolkit 설치 및 Docker 통합
2. Dockerfile 작성 (`nvidia/cuda:12.6-runtime-ubuntu24.04` + code-server + marimo + Python)
3. 3개 compose 파일 + `.env` + `build.sh` 작성
4. `/mnt/shared` 생성, `gpushare` 그룹 설정
5. 이미지 빌드 → `docker compose up -d` → Dockhand 확인
6. vLLM 이미지/모델 결정 후 compose-vllm.yml 완성
