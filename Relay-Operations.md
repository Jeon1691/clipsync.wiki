# 릴레이 운영

릴레이는 Axum HTTP·WebSocket 서버입니다. 페어링 세션과 방·기기 상태를 관리하고, 장치 토큰과 메시지 한도를 검사한 뒤 암호문을 전달합니다. 클라이언트 동작은 [페어링과 동기화](Pairing-and-Sync), 키·신뢰 조건은 [보안과 로컬 저장소](Security-and-Storage)를 함께 읽어 주세요.

## 네트워크 경계

| 경로 | 역할 |
| --- | --- |
| `POST /v1/pairing/create` | 짧은 수명의 페어링 세션 생성 |
| `POST /v1/pairing/join` | 코드로 참가 요청 |
| `GET /v1/ws` | WebSocket upgrade; 이후 hello 메시지에서 인증 |
| `GET /healthz` | 프로세스 상태 확인 |
| `GET /metrics` | 연결·전달·페어링·만료 관련 수치 |

릴레이는 방·페어링·멤버십과 대기 텍스트를 메모리에 보관합니다. 고정 토큰 서명 키가 있더라도 재시작으로 사라지는 방 상태를 복구하지는 못합니다. 토큰 키 교체나 상태 소실 후에는 재페어링이 필요할 수 있습니다. 파일·이미지의 영구 서버 저장소나 다중 인스턴스 공유 상태는 현재 구현에 포함되어 있지 않습니다.

## TLS 배치

기본 서버 시작에는 TLS 인증서·개인 키가 필요합니다. 직접 HTTPS/WSS를 제공하려면 다음과 같이 구성합니다. 예시는 실제 운영값이 아닌 경로·도메인입니다.

```sh
export CLIPSYNC_RELAY_BIND=0.0.0.0:7600
export CLIPSYNC_RELAY_PUBLIC_URL=https://relay.example.com:7600
export CLIPSYNC_RELAY_TLS_CERT_FILE=/etc/clipsync/tls/fullchain.pem
export CLIPSYNC_RELAY_TLS_KEY_FILE=/etc/clipsync/tls/key.pem
clipsync-relay
```

TLS는 1.2·1.3만 허용합니다. 인증서와 키를 함께 제공해야 하며 읽기 실패·크기 초과·불일치 시 시작하지 않습니다. 인증서 교체 후에는 서버를 재시작합니다. 비공개 CA를 사용하는 클라이언트는 `CLIPSYNC_CA_FILE`로 공개 루트 PEM을 추가하고 정상 issuer·hostname 검증을 유지합니다.

프록시가 TLS를 종료한다면 `CLIPSYNC_RELAY_ALLOW_HTTP=true`로 원본 HTTP를 명시적으로 허용하고 원본 접근을 프록시·로컬 네트워크로 제한합니다. 루트 Compose 예제는 호스트 `127.0.0.1:7600`에만 게시하는 로컬 개발 구성입니다.

```sh
docker compose up
```

컨테이너의 내부 listener 주소와 호스트 publish 주소는 구분합니다. 공개 클라이언트 URL은 프록시의 HTTPS 주소를 사용합니다. 기존 Proxmox·Cloudflare Tunnel 배치 자료는 `deploy/proxmox/`에 있습니다.

## 비밀정보와 제한

서명 키는 `CLIPSYNC_RELAY_TOKEN_SECRET` 또는 `CLIPSYNC_RELAY_TOKEN_SECRET_FILE` 중 하나로 공급합니다. 명시적인 키는 최소 32바이트여야 합니다. 미설정이면 OS 난수로 새 키를 생성합니다. 웹훅은 URL과 별도 secret을 함께 설정합니다. 비밀값은 Git·위키·공개 로그에 기록하지 않습니다.

서버는 TLS handshake를 5초·미완료 128개로 제한하고 첫 HTTP 요청에도 제한 시간을 둡니다. HTTP·WS 본문 한도, 페어링·연결 제한이 별도로 적용됩니다. 프록시 환경에서는 실제 TCP peer가 프록시로 보이며 forwarded-IP 헤더를 신뢰 주소로 자동 승격하지 않습니다. 트래픽 제한 설계에서 이 동작을 반영해야 합니다.

## 관측과 장애 확인

상태 점검은 `/healthz`, 수치는 `/metrics`, 상세 진단은 서버 로그로 확인합니다. 클라이언트에서는 `clipsync doctor`로 TLS·클립보드·서비스·릴레이 접속 상태를, `clipsync status`로 데몬과 연결 상태를 확인합니다. 건강 상태 응답만으로 두 기기의 실제 종단간 동기화 성공을 판정하지 않습니다.

구체적인 배포·권한·키 회전 절차는 [자체 호스팅 문서](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/docs/self-hosting.md), [서버 transport 구현](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/crates/clipsync-relay/src/transport.rs), [HTTP 라우터](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/crates/clipsync-relay/src/lib.rs), [운영 배치 디렉터리](https://github.com/Jeon1691/clipsync/tree/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/deploy)를 기준으로 합니다.
