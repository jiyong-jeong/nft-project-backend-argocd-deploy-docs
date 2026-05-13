# 스택

공통 GitOps 컴포넌트는 sibling 문서 참고.

## ingress 옵션

| Ingress controller | 특징 |
|---|---|
| AWS Load Balancer Controller (ALB) | AWS 네이티브. TLS + auth + WAF 통합 |
| nginx ingress | 가장 흔함. 어디서나 동작 |
| Traefik | Auto-discovery, dashboard 포함 |
| Istio Gateway | Service mesh 가 이미 있으면 자연 |

## TLS / DNS 자동화

- **cert-manager** — Let's Encrypt 자동 발급/갱신
- **external-dns** — Ingress → Route53/Cloudflare 자동 반영

이 두 가지가 추가되면 `ingress-patch.yaml` 의 cert ARN / host 가드가 거의 사라진다.

## 두 종류 patch 의 Kustomize 문법

`kustomization.yaml`:
```yaml
resources:
  - ../../base/<app>

patches:
  - path: deployment-patch.yaml      # strategic merge
  - path: ingress-patch.yaml         # strategic merge
  - path: ingress-patch-6902.yaml    # JSON 6902
    target:
      version: v1
      group: networking.k8s.io
      kind: Ingress
      name: <app>-ingress
```

JSON 6902 패치는 `target` 으로 명시적 대상 지정 필수.

## NFT 백엔드의 일반적 의존

| 의존 | 용도 |
|---|---|
| RPC URL (Alchemy/Infura/QuickNode) | 체인 read |
| IPFS gateway (Pinata/nft.storage) | 메타데이터 |
| PostgreSQL | 분석 데이터, holder 정보 캐시 |
| Redis | 메타데이터 캐시, rate limit |
| 외부 marketplace API (OpenSea/Reservoir) | 가격/거래 동기화 |

## 모니터링 권장 지표

- `http_requests_total{path, method, status}`
- `http_request_duration_seconds`
- `rpc_call_duration_seconds{chain, method}` — RPC 응답 시간이 자주 느려짐
- `ipfs_fetch_duration_seconds` — IPFS gateway 변동성 추적

## 보안

- API 인증: JWT 또는 SIWE (Sign-In with Ethereum)
- Rate limit: ingress controller 또는 앱 자체 (`@nestjs/throttler` 등)
- CORS: 프론트엔드 도메인만 허용

## 대안 아키텍처

- **Serverless** (Lambda + API Gateway): k8s 운영 부담 없음. 단 cold start, 외부 의존 통합이 복잡
- **Edge runtime** (Cloudflare Workers, Vercel): 메타데이터 캐시/조회 같은 read-heavy 일부 분리
- **Indexer SaaS** (The Graph, Reservoir, Alchemy NFT API): 자체 indexer 운영 부담 회피
