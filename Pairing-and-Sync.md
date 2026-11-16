# 페어링과 동기화

새 기기 연결은 HTTP로 시작하고, 페어링 메시지 교환과 동기화는 WebSocket을 사용합니다. 공개 배포에서는 HTTPS/WSS를 사용합니다. 다음 도식은 핵심 단계의 요약이며 정확한 메시지 필드는 [인터페이스 명세](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/docs/interfaces.md)에 있습니다.

## 페어링

```mermaid
sequenceDiagram
  actor User as 사용자
  participant A as 생성 기기 A
  participant R as 릴레이
  participant B as 참여 기기 B
  A->>R: POST /v1/pairing/create
  R-->>A: 방 ID, 6자리 코드, 페어링 토큰, 만료 시각
  A-->>User: 코드 표시
  User->>B: 별도의 인증된 채널로 코드 전달
  B->>R: POST /v1/pairing/join
  R-->>B: 세션, 상대 정보, 페어링 토큰
  A->>R: WebSocket hello / 페어링 인증
  B->>R: WebSocket hello / 페어링 인증
  Note over A,B: 아래 메시지는 릴레이를 거쳐 전달됨
  A->>B: SPAKE2 메시지
  B->>A: SPAKE2 메시지
  A->>B: transcript 기반 key_confirm
  B->>A: transcript 기반 key_confirm
  A->>B: 암호화된 device_bind
  B->>A: 암호화된 device_bind
  R-->>A: pairing_complete / 장치 토큰
  R-->>B: pairing_complete / 장치 토큰
  Note over A,B: 검증 성공 후 키와 방 상태를 로컬에 저장
```

코드는 120초 동안 유효하며 한 세션에는 한 참여자만 들어갈 수 있습니다. 6자리 코드는 SPAKE2의 비밀번호로 사용합니다. 프로토콜 버전·세션 ID·기기 ID·SPAKE2 메시지를 transcript에 묶고 역할별 HMAC 확인을 수행합니다. 잘못된 코드나 확인 메시지로는 정상 자격 증명 저장 단계에 도달하지 못합니다.

기기 바인딩의 nonce 도메인은 송신 역할마다 나뉩니다. 같은 세션 wrapping key로 서로 다른 바인딩 메시지를 암호화할 때 nonce가 겹치지 않도록 합니다.

키·방 정보의 내구성 있는 저장은 `spawn_blocking`에서 실행해 Tokio 네트워크 작업을 막지 않도록 합니다. 개별 쓰기는 원자적으로 처리되지만 전체 파일 묶음의 트랜잭션은 아닙니다. 이미 시작한 blocking 작업은 기다리는 future가 취소된 후에도 끝까지 실행될 수 있습니다.

## 클립보드 전송

```mermaid
flowchart LR
  Read["OS 클립보드 / 수동 입력"] --> Check["종류 / 크기 검증"]
  Check --> Encrypt["내용과 manifest 암호화"]
  Encrypt --> Route["릴레이: 인증 / 한도 검사 / 전달"]
  Route --> Verify["상대: 복호화 / 구조 / 크기 / 해시 검증"]
  Verify --> Apply["클립보드 / inbox 적용"]
  Apply --> Guard["변경 서명과 반복 전송 방지 상태 갱신"]
```

텍스트는 암호화된 `text_envelope`로 전달합니다. 이미지·파일은 암호화된 manifest와 바이너리 청크를 사용합니다. 전송별 키는 방 epoch 키와 transfer ID에서 파생합니다. 파일명·MIME·해시·이미지 크기는 암호화된 manifest 안에 있으며, 릴레이는 방·장치·전송 ID와 종류·시각 등의 라우팅 헤더를 봅니다.

수신 측은 청크 개수·인덱스·중복·합계 크기·manifest 정합성과 해시 등을 검사합니다. 파일명은 안전한 basename으로 정리한 뒤 inbox에 기록합니다. 원격 항목을 클립보드에 쓴 뒤 서명과 반복 방지 상태를 갱신해 같은 내용이 양쪽에서 계속 재전송되는 것을 줄입니다.

## 접속이 끊겼을 때

데몬은 세션 실패 후 재접속을 시도합니다. 이미 페어링된 기기는 장기 X25519 장치 키를 사용하는 `Noise_KK_25519_AESGCM_SHA256` 핸드셰이크를 수행합니다. 실제 내용 암호화는 계속 현재 방 epoch 키를 사용하므로, Noise 재접속이 저장된 내용의 전방향 비밀성을 제공하는 것은 아닙니다.

릴레이는 수신자별 최신 암호화 텍스트 한 건을 최대 60초 메모리에 대기시킬 수 있습니다. 이미지·파일은 상대가 접속 중일 때 전달하며 서버에 파일을 조립하거나 디스크에 보관하지 않습니다. 재접속 큐는 장기 보관함이 아닙니다.

## 주요 한도

| 항목 | 값 |
| --- | --- |
| 페어링 | 120초, 최대 시도 3회, 참여자 1명 |
| 텍스트 | 256 KiB |
| 이미지 | 16 MiB |
| 파일 | 파일당 64 MiB, 최대 16개, 합계 128 MiB |
| 청크 평문 | 256 KiB |
| WebSocket 프레임 | 384 KiB |
| 메시지 TTL | 기본 60초, 프로토콜 상한 300초 |

현재 송신 구현은 60초 TTL을 사용합니다. `room create --ttl`은 페어링 코드의 120초 수명을 연장하지 않습니다. 데몬 IPC를 통한 수동 `push`는 현재 로컬 기록 경로이므로 상대 수신 확인으로 해석하지 않습니다. 자동 실시간 송신은 클립보드 감시 경로를 사용합니다.

근거: [페어링 조정](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/crates/clipsync-core/src/pairing.rs), [동기화 엔진](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/crates/clipsync-core/src/engine.rs), [프로토콜](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/docs/protocol.md), [한도 상수](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/crates/clipsync-protocol/src/limits.rs), [인터페이스별 현재 동작](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/docs/interfaces.md).
