# kube-chatops-deploy

kube-chatops(AIOps, MLOps) 애플리케이션의 배포 매니페스트입니다.
클러스터 플랫폼은 [`UHeeJoon/homelab`](https://github.com/UHeeJoon/homelab), 소스 코드는 [`UHeeJoon/kube-chatops`](https://github.com/UHeeJoon/kube-chatops)에 있습니다.

[위키](https://github.com/UHeeJoon/kube-chatops-deploy/wiki)에 네임스페이스·앱마다 배포 구성과 만든 과정, 겪은 문제를 정리해 두었습니다.

[배포 규칙과 CI](https://github.com/UHeeJoon/kube-chatops-deploy/wiki/배포-규칙과-CI) · [새 워크로드 올리기](https://github.com/UHeeJoon/kube-chatops-deploy/wiki/새-워크로드-올리기) · [알림 연동](https://github.com/UHeeJoon/kube-chatops-deploy/wiki/알림-연동) · [mcp 와 agent](https://github.com/UHeeJoon/kube-chatops-deploy/wiki/mcp-와-agent) · [n8n](https://github.com/UHeeJoon/kube-chatops-deploy/wiki/n8n) · [mlops](https://github.com/UHeeJoon/kube-chatops-deploy/wiki/mlops) · [demo](https://github.com/UHeeJoon/kube-chatops-deploy/wiki/demo) · [demo 보안](https://github.com/UHeeJoon/kube-chatops-deploy/wiki/demo-보안) · [aiops PostgreSQL](https://github.com/UHeeJoon/kube-chatops-deploy/wiki/aiops-PostgreSQL)

## 구조

```
<네임스페이스>/<앱>/    폴더 하나 = Argo CD App 하나 (kube-chatops-<네임스페이스>-<앱>)
scripts/               생성 파일을 만드는 스크립트와 평가 스크립트 (배포되지 않음)
.github/workflows/     배포 전 검사와 release 승격
```

| 네임스페이스 | 앱 폴더 | 내용 |
|---|---|---|
| `aiops` | `agent`, `chat-gateway`, `n8n`, `mcp-runbook`, `postgres` | 조사 에이전트, Slack·GitHub 게이트웨이, 승인·조치 워크플로(n8n), 런북 검색 MCP 서버, 이들이 함께 쓰는 PostgreSQL |
| `mcp` | `mcp-observe`(쿠버네티스·Prometheus·Loki 조회), `mcp-anomaly` | 에이전트가 부르는 읽기 전용 MCP 서버 |
| `demo` | `demo-app`, `load-gen`, `waf`, `alerts`, `security`, `attack-lab`, `attack-runner`, `mcp-reader` | 장애 주입용 앱과 부하 생성기, 웹 방화벽, 알림 규칙, 런타임 차단·격리 정책, 보안 검증용 취약 앱, 3시간마다 공격을 돌리는 생성기(지금은 멈춰 둠), mcp-observe 가 demo 를 읽는 권한 |
| `mlops` | `mlflow`, `pipeline`, `anomaly-serve`, `policy-learn`, `runtime-judge`, `storage` | MLflow, 이상 탐지 모델 학습 파이프라인, 모델 서빙(KServe), 정책 제안 학습, 런타임 이상 판단(1분마다 파드 안 세션의 위험도), MinIO 접근 키 |

Argo CD Application 은 이 저장소에 두지 않습니다. homelab 의 ApplicationSet `kube-chatops-apps`가 `release` 브랜치의 `<네임스페이스>/<앱>` 폴더마다 App 을 만들고, AppProject `kube-chatops`가 소스와 배포 대상을 제한합니다. 폴더를 지워도 App 과 리소스는 자동으로 지워지지 않습니다.

## 배포 흐름

```
kube-chatops CI: 이미지 빌드 → cosign 서명 → 이 저장소 main 의 digest 를 바꿔 커밋
        ↓
이 저장소 CI (main 에 push 될 때마다): 비밀 값 검사 · 매니페스트 규칙 검사 · 서명 검증
        ↓ 모두 통과
main 을 release 로 fast-forward (승격) → Argo CD 가 release 를 읽어 반영
```

- Argo CD 는 `release` 브랜치만 읽습니다. `main`에 올린 것만으로는 배포되지 않습니다.
- 사람이 고친 커밋, 소스 저장소 CI 가 올린 이미지 갱신 커밋(`chore(agent …): 이미지 갱신 <소스 커밋>`), n8n 이 Slack 승인을 받아 올린 커밋이 모두 같은 검사를 거칩니다.
- 이미지 갱신은 **이미 매니페스트에 있는 digest 를 새 값으로 바꾸는 방식**입니다. 새 서비스의 첫 digest 는 사람이 직접 넣어야 합니다.
- PR에서는 검사만 돌고 승격은 하지 않습니다.

## 규칙

CI(`.github/workflows/ci.yml`)가 검사하고, 같은 내용을 클러스터의 AppProject 와 Kyverno 정책이 한 번 더 막습니다.

- 앱 폴더에는 `.yaml` 매니페스트만 둡니다. `.yml`, `.json`, kustomization, `Chart.yaml`, `values*.yaml`은 둘 수 없습니다. Argo CD 가 이런 파일을 만나면 다른 방식으로 읽어서, 한 장씩 보는 검사를 비켜 가기 때문입니다. 외부 Helm 차트를 쓸 때는 `scripts/render.sh`로 렌더링한 결과만 커밋합니다 (values 파일은 앱 폴더 밖에 둡니다).
- 매니페스트의 `metadata.namespace`는 폴더의 네임스페이스와 같아야 합니다. 다른 네임스페이스에 권한이 필요하면 그 네임스페이스 폴더에 Role 을 둡니다 (예: `demo/mcp-reader/`).
- 클러스터 범위 리소스(Namespace, CRD, ClusterRole, ClusterRoleBinding, PersistentVolume, StorageClass, PriorityClass, 웹훅 설정), Argo CD 리소스, ResourceQuota, LimitRange 는 둘 수 없습니다. 필요하면 homelab 에 추가합니다.
- RoleBinding 은 같은 네임스페이스의 Role 만 가리킬 수 있습니다. Role에는 `roles`·`rolebindings` 리소스나 `escalate`·`bind`·`impersonate`·`*` 동사를 줄 수 없습니다.
- 자체 이미지(`ghcr.io/uheejoon/*`)는 digest(`@sha256:…`)로 고정해야 하고, `kube-chatops`의 `build.yml`이 main 에서 서명한 이미지여야 합니다. 클러스터에서는 Kyverno 가 네 네임스페이스의 **모든** 파드 이미지에 digest 를 요구하므로, 외부 이미지와 오퍼레이터가 넣는 사이드카·init 이미지도 digest 로 고정합니다.
- 비밀 값은 `ExternalSecret`만 둡니다. 네임스페이스마다 있는 SecretStore `vault`를 쓰고, Vault 경로는 `secret/kube-chatops/*`입니다. 클러스터 안에서만 쓰는 토큰과 DB 비밀번호는 ESO 의 `Password` 생성기로 만들어 어디에도 적지 않습니다.

## 새 워크로드 올리기

1. **폴더를 만듭니다.** `<네임스페이스>/<앱>/`에 `.yaml`을 둡니다. 네임스페이스는 `aiops`, `mcp`, `demo`, `mlops` 가운데 하나입니다. 새 네임스페이스가 필요하면 homelab 에서 먼저 만들고 CI 의 검사 대상 폴더에도 더해야 합니다. 기존 앱 폴더(예: `mcp/mcp-observe/`)를 본으로 삼으면 Deployment, Service, ServiceMonitor, ExternalSecret, NetworkPolicy 구성을 그대로 따라갈 수 있습니다.
2. **이미지를 digest 로 적습니다.** 자체 이미지는 소스 저장소 CI 가 한 번 빌드·서명한 뒤 그 digest 를 직접 넣습니다. 이후 갱신은 자동입니다.
3. **네트워크 정책을 함께 둡니다.** 네 네임스페이스는 기본 차단이고 DNS 와 메트릭 수집만 플랫폼 기준선(`platform-baseline`)이 열어 줍니다. 들어오고 나가는 곳을 앱 폴더의 NetworkPolicy 로 엽니다. 외부 도메인은 CiliumNetworkPolicy 의 `toFQDNs`로, kube-apiserver 와 게이트웨이는 Cilium 엔터티(`kube-apiserver`, `ingress`)로 엽니다. 받는 쪽이 다른 폴더나 homelab 이면 그쪽 정책도 열어야 합니다.
4. **비밀 값은 Vault 에 넣고 ExternalSecret 으로 받습니다.** 네임스페이스마다 읽을 수 있는 Vault 경로가 정해져 있어, 새 경로를 쓰려면 homelab 의 Vault 정책도 바꿔야 합니다.
5. **`main`에 push하고 CI 를 봅니다.** 통과하면 `release`로 승격되고 Argo CD 에 `kube-chatops-<네임스페이스>-<앱>`이 생깁니다.

필요하면 아래 것들을 더합니다. 워크로드나 연결 목록에 선언하는 방식이라 플랫폼이나 워크플로 코드를 고치지 않습니다.

### 런타임 보호 라벨

파드 템플릿(`spec.template.metadata.labels`)에 `kube-chatops.io/runtime-guard`를 붙이면 homelab 의 클러스터 TracingPolicy(`tetragon-policies/runtime-guard.yaml`)가 그 파드를 대상으로 삼습니다. 정책은 이 저장소에 없고, 워크로드는 라벨로 참여만 합니다.

| 값 | 동작 | 지금 붙은 곳 |
|---|---|---|
| `audit` | 내려받기·정찰 도구, 패키지 관리자 실행과 시스템 경로 지우기를 기록만 합니다 | `demo/attack-lab`의 php, python, java |
| `enforce` | 내려받기·정찰 도구(curl, wget, nc, nmap, ssh 등)와 패키지 관리자(apt, apk, pip, npm 등) 실행을 그 자리에서 종료합니다. 셸은 막지 않습니다 | `demo/demo-app`, `demo/load-gen`, `demo/waf` |

새 워크로드는 `audit`로 며칠 본 뒤 `enforce`로 올립니다. 프로브나 시작 스크립트가 curl·wget 을 쓰는 이미지는 `enforce`에서 그 실행이 죽으므로 먼저 기록으로 확인합니다. 정책 제안 학습(`mlops/policy-learn`)이 "`enforce`로 올려도 된다"고 제안하고 Slack 에서 승인되면, n8n 이 `<네임스페이스>/<워크로드>/deployment.yaml`의 `audit`를 `enforce`로 바꾸는 PR 을 올립니다. 그래서 라벨은 그 경로의 파일에 한 번만 적습니다.

### 조치 허용 어노테이션

Slack 승인 버튼으로 재시작·증설·롤백을 받으려면 Deployment 의 `metadata.annotations`에 선언합니다. 선언이 없는 Deployment 는 조치 대상이 아닙니다.

```yaml
metadata:
  annotations:
    kube-chatops.io/actions: "restart,scale,rollback"         # 허용할 조치만 적습니다
    kube-chatops.io/manifest: "demo/demo-app/deployment.yaml"  # 증설·롤백이 고칠 파일 (이 저장소 기준, 같은 네임스페이스 폴더 안)
    kube-chatops.io/max-replicas: "6"                          # 증설 상한. 없으면 4
```

재시작은 조치 계정(`aiops/n8n-actions`)이 클러스터에서 하고, 증설과 롤백은 n8n 이 이 저장소에 커밋을 올려 위의 배포 흐름을 그대로 탑니다. 네임스페이스 단위 허용은 그 네임스페이스에 조치 계정용 RoleBinding 과 격리 정책을 두는 것입니다 (`demo/security/rbac.yaml`, `demo/security/quarantine.yaml`을 같은 내용으로). 조치 계정이 실제로 바꿀 수 있는 범위는 homelab 의 승인 정책 `kube-chatops-actions-*`가 다시 좁힙니다.

### 수정안 대상

장애 보고서의 [수정안 만들기] 로 에이전트가 고칠 수 있는 파일은 게이트웨이의 연결 목록 `aiops/chat-gateway/repos.yaml` 이 정합니다. 이 저장소의 워크로드 매니페스트는 연결 `workloads`(`role: manifests`)로 열려 있고, `aiops`·`mcp`·보안 폴더는 막혀 있습니다.

- 코드까지 고치게 하려면 소스 저장소 연결에 `role: code`, 이미지 이름과 저장소 안 경로(`images`), 판정할 CI 검사(`checks`)를 적습니다 (예: `demo-code`).
- 연결 목록을 고친 뒤에는 `aiops/chat-gateway/deployment.yaml` 의 `kube-chatops/repos-rev` 를 올려 게이트웨이를 다시 띄웁니다.
- 에이전트는 `fix/` 브랜치에만 쓰고, 기본 브랜치에는 사람이 [PR 올리기] 를 눌러야 PR 로 들어갑니다. 서버 dry-run 에 쓰는 계정 `aiops/fix-dryrun` 은 dry-run 요청만 통과합니다.

### 알림 규칙의 칸

PrometheusRule 의 어노테이션이 Slack 알림 글의 칸이 됩니다. 규칙만 채우면 n8n·chat-gateway 코드는 고치지 않습니다. 알림은 라벨 `kube_chatops: "true"` 가 있으면 n8n 의 AI 조사 경로로, 없으면 chat-gateway 의 플랫폼 경로로 갑니다.

| 어노테이션 | 들어가는 곳 | 쓰는 경로 |
|---|---|---|
| `title` | 굵은 머리 한 줄 | 둘 다 |
| `impact` | 영향 | 둘 다 |
| `action` | 할 일 | 둘 다 |
| `value` | 근거 칸. `이름: 값 (비교)` 를 줄바꿈이나 ` \| ` 로 이어 최대 4개 | 둘 다 |
| `window` | 건수를 세는 규칙의 구간 (`15m`). 해소 글이 "15분 동안 새로 생기지 않았습니다" 로 나옴 | 플랫폼 |
| `description` | 확인 명령(`kubectl`, `curl` 등)이 있을 때만 스레드 댓글로 | 플랫폼 |

예 (`demo/security/flow-rules.yaml`):

```yaml
annotations:
  title: 'demo/{{ $labels.source_workload }} 에서 여러 곳으로 연결 시도 5분 {{ $value | printf "%.0f" }}번 막힘 (포트 스캔 의심)'
  impact: '연결은 막혔습니다. 다른 서비스를 찾으려고 훑어보는 행동입니다.'
  action: '조사 결과 확인. 보안 시험용 파드가 아니면 격리 검토'
```

## 생성 파일

아래 파일은 스크립트가 만듭니다. 직접 고치면 다음 생성 때 덮어써집니다.

| 파일 | 만드는 명령 |
|---|---|
| `aiops/n8n/workflows.yaml` (ConfigMap `n8n-workflows`, 워크플로 8개) | `python3 scripts/gen-n8n-workflows.py ../kube-chatops/n8n/workflows` |
| `aiops/agent/dashboard.yaml` | `python3 scripts/gen-agent-dashboard.py aiops/agent/dashboard.yaml` |
| `mlops/anomaly-serve/dashboard.yaml` | `python3 scripts/gen-anomaly-dashboard.py mlops/anomaly-serve/dashboard.yaml` |
| `demo/alerts/dashboard.yaml` | `python3 scripts/gen-incident-dashboard.py demo/alerts/dashboard.yaml` |

워크플로의 원본은 kube-chatops 저장소의 JSON입니다. 생성기는 내용 해시를 `aiops/n8n/deployment.yaml`의 `kube-chatops/workflows-sha` 어노테이션에도 적어서, 워크플로가 바뀌면 n8n 이 다시 뜨며 새로 가져옵니다. n8n 은 `Recreate`에 init 컨테이너로 뜨므로 init 이 실패하면 n8n 전체가 멈춥니다. `aiops/n8n/`의 ConfigMap 에 든 스크립트를 고칠 때는 `node --check`와 로컬 실행을 거친 뒤 올립니다.

## 평가 스크립트

- `scripts/scenario-eval.py`: demo-app 에 장애(메모리 누수, 지연, 오류)를 넣고 알림 → 조사 → Slack 보고가 원인을 맞히는지 잽니다.
- `scripts/attack-replay.py`: 막기로 한 공격을 한 번에 재현하고 차단, 알림, 격리, 보고까지 걸린 시간을 잽니다.

둘 다 실제 알림이 울리고 조사 비용이 듭니다. 사용법과 주의는 각 스크립트 머리말에 있습니다.
