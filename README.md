# NFT 프로젝트 백엔드 — ArgoCD + Kustomize 배포 노트

> 특정 NFT 컬렉션 프로젝트의 백엔드 API 서버(REST + ingress + DB 연동)를 Kubernetes 위에 dev/qa/prod 환경으로 운영하기 위한 ArgoCD + Kustomize overlay 구조 정리. 일반 web 백엔드의 GitOps 배포 + NFT 도메인 특화 포인트가 결합된 케이스의 관찰자 시점 문서.

**카테고리:** NFT 프로젝트 백엔드 API 서버의 GitOps 배포
**스택:** Kubernetes, ArgoCD, Kustomize, Jenkins, ingress (ALB/nginx)
**눈여겨볼 지점:**
- JSON 6902 patch 와 strategic merge patch 가 한 overlay 에 공존 (`-ingress-patch.yaml` + `-ingress-patch-6902.yaml`)
- ingress 노출 — 외부 사용자가 호출하는 API 라는 시사점
- listener 와 달리 multi-replica + RollingUpdate 가 자연

## 목차

- [아키텍처](./ARCHITECTURE.md) — web 백엔드 + GitOps 흐름
- [배운 점](./LESSONS.md) — 두 종류 patch 의 차이, ingress 운영 함정
- [스택](./STACK.md) — 구성 요소

> **공통 GitOps 패턴**은 [`postgres-listen-notify-argocd-deploy-docs`](https://github.com/jiyong-jeong/postgres-listen-notify-argocd-deploy-docs) 와 동일.
