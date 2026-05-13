# 배운 점

> 공통 GitOps/Kustomize 함정은 `postgres-listen-notify-argocd-deploy-docs` 참고. 여기서는 web 백엔드 + NFT 도메인 특화.

## ingress + 두 종류 patch 의 함정

### Strategic merge 와 6902 의 적용 순서
Kustomize 는 strategic merge 를 먼저, 그 다음 JSON patch 를 적용. 같은 필드를 둘 다 수정하면 6902 가 이김. 운영자가 둘을 동시 수정하면서 한 쪽만 효과 보이는 사고 발생.

→ 권장: 한 필드는 한 방식으로만 패치. 명시적 주석 (`# 이 필드는 6902 에서 처리`) 으로 분담 표시.

### Host 변경 시 cert 도 변경
ingress host 가 환경별로 다르면 TLS cert 도 환경별로 달라야 한다. cert ARN 패치를 잊으면 SSL handshake 실패.

### `host` array 의 순서 의존
JSON 6902 의 `/spec/rules/0/host` 는 array index 에 의존. base 에서 rules 순서가 바뀌면 overlay 의 patch 가 다른 host 를 건드림 → silent fail.

→ 권장: 6902 사용 시 base 를 동결하거나, host 별로 별도 ingress 로 분리.

## NFT 백엔드 도메인 함정

### RPC URL 의 rate limit
무료 RPC (Polygon `rpc-mumbai.maticvigil.com` 등) 는 빈번한 호출 시 429. 메타데이터 lookup 이 user request 마다면 운영 중 timeout 폭주.

→ 권장: 메타데이터/holder 정보는 캐시 + 배치 동기화. 직접 RPC 호출은 가능한 한 줄임.

### IPFS gateway 의 가변 latency
Public IPFS gateway 는 응답이 느리고 가끔 timeout. 이미지 URL 을 직접 IPFS 로 반환하면 사용자 체감 느림.

→ 권장: 자체 CDN/캐시. 또는 `nft.storage` 같은 매니지드 IPFS.

### 컨트랙트 주소가 환경별로 다름
Mumbai (test) 의 컨트랙트와 Polygon mainnet 의 컨트랙트가 별개. 백엔드 env 에 `CONTRACT_ADDRESS` 를 환경별로 핀. dev/qa overlay 에 prod 컨트랙트가 들어가면 데이터 오염.

### 메타데이터 immutability
IPFS / Arweave 메타데이터는 영구. 한 번 published 된 메타데이터에서 typo 발견하면 변경 불가 → 새 CID 발급 + tokenURI 업데이트. 백엔드 운영이 "메타데이터 v2 발급" 같은 1회성 작업을 자주 한다.

## web 백엔드 일반 함정

### `terminationGracePeriodSeconds` 가 짧음
기본 30s. graceful shutdown 중 long-poll / WebSocket 이 종료 안 되면 사용자 측에서 강제 끊김 경험.

→ 권장: 백엔드 종료 처리 시간 + 5초 정도. WebSocket 있으면 더 길게.

### Probe 의 너무 엄격한 임계치
liveness probe failure threshold 가 낮으면, 일시적 GC stall 에 pod 가 재시작. → `failureThreshold: 3+`.

### HorizontalPodAutoscaler 의 cold start
HPA 가 트래픽 증가에 따라 새 pod 띄우려 해도 image pull + 앱 부팅에 30s+. 갑작스러운 spike 에 대비하려면 baseline replicas 를 적당히 높게.

## 일반화 가능한 교훈

1. **두 종류 patch 가 한 overlay 에 있으면 적용 순서를 명시적으로 의식**
2. **외부 의존(RPC, IPFS, 외부 API)은 환경 변수로, 핀 박는 게 안전**
3. **NFT 백엔드는 캐시 레이어가 거의 필수** — 직접 RPC 호출 백엔드는 빠르게 무너진다

---

> TODO: 본 백엔드의 실제 운영 사건 추가.
