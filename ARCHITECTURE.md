# 아키텍처

## web 백엔드 배포의 단순 구조

```
사용자/프론트엔드
     │ HTTPS
     ▼
ingress (ALB / nginx ingress controller)
     │
     ▼
Service (ClusterIP)
     │
     ▼
Deployment (replicas N)
     │
     ▼
Pod ──► PostgreSQL (외부 RDS 또는 in-cluster)
        Redis
        외부 서비스 (블록체인 RPC, 메타데이터 IPFS gateway 등)
```

listener 와 달리 외부 호출을 받으므로 ingress + LoadBalancer 가 필수.

## 두 종류 ingress patch 의 공존

본 repo 의 흥미로운 부분:

```
overlays/<env>/
├── *-ingress-patch.yaml        ← strategic merge patch
└── *-ingress-patch-6902.yaml   ← JSON Patch (RFC 6902)
```

### Strategic merge patch
- YAML 기반. 일반적/직관적
- 한계: `array` 안의 특정 원소 교체/삭제는 약함

```yaml
# strategic merge: spec.rules[0].host 를 통째로 override
spec:
  rules:
  - host: api.dev.example.com
    http: { paths: ... }
```

### JSON 6902 patch
- 명확한 path 기반 (`/spec/rules/0/host`)
- array index 단위 정밀 제어 가능

```yaml
# 6902: 특정 원소만 변경
- op: replace
  path: /spec/rules/0/host
  value: api.dev.example.com
```

### 왜 둘 다 쓰는가
보통 한 가지만으로 충분하지만, 다음 상황에서 둘이 공존:
- 한 ingress 가 두 host 를 가짐 (`api.<env>.<domain>` + `webhook.<env>.<domain>`)
- 환경별로 한 host 만 변경하고 싶음 → strategic merge 로는 array 일부 교체가 어렵 → 6902 로 정밀 조작
- 다른 host 는 strategic merge 로 일괄 교체

이 패턴은 **kustomize 운영이 성숙해진 흔적**.

## RollingUpdate 가 자연

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

stateless API 서버 → 두 버전 동시 존재 가능. downtime 0.

listener (앞 docs) 와 가장 큰 차이점.

## 환경 변수 / Secret 패턴

`*-deployment-env.yaml` 에 `DATABASE_URL`, `REDIS_URL`, 외부 API 키들. 평문 git 금지 → SealedSecret / ExternalSecrets.

NFT 백엔드의 일반적 의존:
- RPC URL (블록체인 노드)
- IPFS gateway 키 (Pinata, NFT.Storage 등)
- 메타데이터 캐시용 Redis
- 분석 데이터용 PostgreSQL

## ingress controller 별 annotation 차이

본 repo 의 `*-ingress-patch.yaml` 이 어느 controller 를 가정하는지가 환경 이식성을 결정.

| controller | 대표 annotation |
|---|---|
| AWS ALB | `alb.ingress.kubernetes.io/listen-ports`, `alb.ingress.kubernetes.io/certificate-arn` |
| nginx ingress | `nginx.ingress.kubernetes.io/rewrite-target`, `nginx.ingress.kubernetes.io/ssl-redirect` |
| Traefik | `traefik.ingress.kubernetes.io/router.entrypoints` |

여러 cluster 에 같은 manifest 를 적용하려면 controller 추상화가 필요. 본 repo 는 한 controller 에 핀.

## GitOps 흐름

`postgres-listen-notify-argocd-deploy-docs` 와 동일. Jenkins 가 image tag sed → git push → ArgoCD reconcile.
