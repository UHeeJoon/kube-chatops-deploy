# attack-lab

보안 탐지를 검증하려고 **일부러 취약하게 만든** 앱이다. 실제 서비스에 쓰지 않는다.
앱 셋(`php.yaml`, `java.yaml`, `python.yaml`)이 Argo CD 앱 `kube-chatops-demo-attack-lab` 하나로 배포된다.

- php: `cmd.php?c=<명령>` 이 그대로 셸에서 실행된다 (업로드된 웹셸 흉내)
- php: `upload.php?p=<경로>[&x=1]` 이 요청 본문을 그 경로에 쓴다 (검사 없는 업로드, 웹 루트가 쓰기 가능), `run.php?b=<파일>` 이 셸 없이 직접 실행한다 (셸 차단 우회 흉내)
- java: `/run?c=<명령>` 이 그대로 셸에서 실행된다 (Log4Shell 같은 원격 실행 흉내)
- python: `/run?c=<명령>` 이 그대로 셸에서 실행된다 (python 웹 앱의 원격 실행 흉내, demo-app 과 같은 이미지). 지금은 `webshell-python-audit` 이 **기록만** 한다 (차단 전환 전, 보안 검토 7)

안전장치
- HTTPRoute 없음, NetworkPolicy 로 들고 나는 통신 모두 차단. 들어올 수 있는 곳은 파드 안(`kubectl exec`)과 공격 생성기 `demo/attack-runner` 의 웹 포트뿐이다 (`service.yaml`, `networkpolicy.yaml` 의 `attack-lab-from-attack-runner`).
- 런타임 보호 라벨 `kube-chatops.io/runtime-guard: audit`: curl·wget·패키지 설치·시스템 경로 지우기를 **기록만** 한다 (demo-app 등은 `enforce` 라 curl·wget 실행이 종료된다). 아래 재현이 파드 안의 curl·wget 을 쓰기 때문이다.
- demo 의 TracingPolicyNamespaced `webshell-block` 이 셸 실행을, `webroot-tamper-block`·`dropper-block`·`privesc-block` 이 웹 루트 쓰기·투하 파일 실행·권한 상승을 커널에서 막는다. 정책은 `demo/security/tracingpolicy.yaml`, `demo/security/runtime-policies.yaml`, 알림 규칙은 `demo/security/prometheusrule.yaml` 에 있다.

재현
```sh
kubectl -n demo exec deploy/attack-lab-php -- curl -s 'localhost/cmd.php?c=id'
kubectl -n demo exec deploy/attack-lab-java -- wget -qO- 'localhost:8080/run?c=id'
kubectl -n demo exec deploy/attack-lab-python -- python3 -c "import urllib.request as u; print(u.urlopen('http://localhost:8080/run?c=id').read().decode())"
```
php 와 java 는 차단되면 응답이 비거나 오류이고, Tetragon 이벤트와 `DemoWebshellBlocked` 알림이 생긴다. 같은 파드에서 5분 안에 세 번쯤 반복하면 `DemoWebshellRepeated` 로 바뀌어 n8n 이 파드를 격리한다.
python 은 아직 기록만 하므로 명령이 그대로 실행되고 알림도 없다. `webshell-python-audit` 이벤트가 남는지만 본다.

```sh
# 웹셸 파일 심기 → 쓰기 거부 (DemoFileTamperBlocked)
kubectl -n demo exec deploy/attack-lab-php -- curl -s --data-binary '<?php system($_GET[0]);' 'localhost/upload.php?p=/var/www/html/uploads/s.php'
# 실행 파일 투하 후 셸 없이 실행 → 종료 + 격리 (DemoCompromiseBlocked)
kubectl -n demo exec deploy/attack-lab-php -- sh -c "curl -s --data-binary @/usr/bin/id 'localhost/upload.php?p=/tmp/x&x=1' && curl -s 'localhost/run.php?b=/tmp/x'"
```

실제로 알림이 울리고 에이전트가 조사한다 (비용이 든다). 격리된 파드는 증거로 남으므로 확인이 끝나면 Slack 의 승인 버튼으로 지운다.
공격 생성기 `demo/attack-runner` (CronJob) 는 3시간마다 시나리오 하나와 "조용한 공격"(둘러보기, kill, 지우기, 기록 지우기, 감싼 명령)을 네트워크로 돌린다. 격리된 attack-lab 파드는 3시간 뒤 그 작업이 지운다. 지금은 멈춰 두었다(`demo/attack-runner/cronjob.yaml` 의 `suspend: true`). 다시 돌리려면 그 값을 `false` 로 바꿔 커밋한다. Argo CD 가 저장소 값으로 맞추므로 `kubectl patch` 로 바꾸면 되돌려진다.

전체 공격을 한 번에 다시 재현하고 시간을 재려면 `scripts/attack-replay.py` 를 쓴다 (이 스크립트는 자기가 격리시킨 attack-lab 파드를 끝날 때 지운다).
