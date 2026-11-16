# 보안과 로컬 저장소

ClipSync는 클라이언트에서 내용을 암호화하고 상대 클라이언트에서 복호화합니다. 정상 프로토콜에서 릴레이는 평문·파일명·방 암호화 키를 받지 않으며, 라우팅 메타데이터와 접속·전달 시점은 볼 수 있습니다.

## 신뢰 경계

| 경계 | 보호하는 내용과 전제 |
| --- | --- |
| 클라이언트 ↔ 릴레이 | HTTPS/WSS가 서버 신원과 전송 구간을 검증합니다. 내용은 별도로 종단간 암호화합니다. |
| 페어링 참가자 사이 | 코드를 별도의 인증된 채널로 공유합니다. SPAKE2와 transcript 확인으로 키 설정을 검증합니다. |
| 로컬 사용자 환경 | 잠금 해제된 기기·동일 사용자 프로세스·관리자·OS 서비스는 신뢰 환경에 속합니다. |
| 수신 파일 ↔ 파일시스템 | 크기·manifest·해시·청크 구조를 검증하고 파일명을 제한합니다. |
| 릴레이 ↔ 웹훅 | 외부 URL과 DNS 결과를 검증하고 검증한 주소로만 연결합니다. |

페어링 코드는 릴레이가 생성합니다. 따라서 현재 모델은 프로토콜을 따르면서 내용을 엿보려는 운영자를 대상으로 하며, 코드를 알고 적극적으로 참가자를 사칭하는 악성 릴레이까지 보호한다고 가정하지 않습니다. 연결 대상 릴레이를 신뢰하고 기기 자체를 보호해야 합니다.

## 키와 자격 증명

| 종류 | 역할 | 수명·운영 특성 |
| --- | --- | --- |
| X25519 장치 키 | 장치 식별, Noise static key, epoch wrapping | 장기 로컬 비밀정보 |
| 페어링 확인·wrapping 키 | transcript 확인과 바인딩 보호 | 페어링 과정에서 파생되는 비밀정보 |
| 방 root 키 | 첫 epoch 키 파생 | 릴레이에 전송하지 않음 |
| 방 epoch 키 | 내용 암호화에 필요한 전송별 키의 기반 | 현재 클라이언트는 재페어링할 때까지 초기 키를 유지 |
| 전송별 content key | 텍스트·manifest·청크의 AES-GCM 처리 | epoch 키와 transfer ID에서 HKDF로 파생 |
| 장치 토큰 | 릴레이 방 접근 인증 | 로컬 비밀 파일에 별도 저장 |
| 릴레이 토큰 서명 키 | 서버 발급 토큰의 HMAC 검증 | 서버 운영자가 환경 또는 비밀 파일로 공급; 미설정 시 OS 난수로 생성 |

릴레이의 토큰 폐기는 방 내용 키 회전과 다른 동작입니다. 현재 클라이언트는 멤버십 변경 시 방 키를 자동 회전하지 않습니다. 새 방 키가 필요하면 재페어링합니다. 장기 epoch 비밀정보가 유출되면 그 키에서 파생한 저장·기록된 내용도 노출될 수 있으며, 저장된 내용의 완전한 전방향 비밀성은 제공하지 않습니다.

## 로컬 파일 배치

`CLIPSYNC_HOME`을 지정하면 다음처럼 분리됩니다. 지정하지 않으면 OS별 기본 디렉터리를 사용하며, `CLIPSYNC_CONFIG_DIR`·`CLIPSYNC_DATA_DIR` 등으로 일부 경로를 바꿀 수 있습니다.

```text
CLIPSYNC_HOME/
├── config/config.toml    사용자 설정
├── data/                방·기기 메타데이터와 비밀 파일
├── logs/                진단 로그
├── inbox/               수신 파일
└── run/                 IPC·PID 등 실행 상태
```

장치·방 키는 private 파일을 우선 읽고, 가능한 환경에서 macOS Keychain·Windows Credential Manager에도 미러링합니다. 현재 Linux에는 Secret Service 백엔드가 활성화되어 있지 않습니다. 장치 토큰은 `device-token-<hex-room-id>.secret`, 웹훅 자격 증명은 `webhook.secret`에 따로 저장하며 이 두 종류는 keychain fallback을 사용하지 않습니다.

새 `state.json`·`config.toml` 직렬화는 해당 토큰·웹훅 비밀값을 포함하지 않습니다. 레거시 inline 자격 증명을 읽으면 private 비밀 파일 저장에 성공한 뒤 메타데이터를 원자적으로 교체합니다. 비밀 파일이 사라지면 새 값을 만들어 복구한 것처럼 진행하지 않고 오류를 반환합니다. 마이그레이션은 파일별 쓰기와 순서를 보장하며 여러 파일을 묶는 트랜잭션은 아닙니다.

Unix 비밀 파일은 `0600`, 데이터·inbox 디렉터리는 `0700`을 사용합니다. Windows는 사용자 프로필 ACL을 신뢰합니다. 상태를 백업할 때는 메타데이터뿐 아니라 private 데이터 전체를 보호해야 하며, 마이그레이션한 상태를 구버전으로 되돌리는 대신 재페어링을 사용합니다.

## 웹훅

웹훅은 항목 종류·opaque ID·암호화 크기·시각·상태 등의 메타데이터를 전달합니다. HMAC-SHA-256으로 timestamp·event ID·실제 JSON 본문을 묶어 서명합니다. 매번 DNS를 해석하고, 비공개·특수 주소가 섞인 응답도 거부하며, 검증한 주소에 연결을 고정합니다. 리디렉션과 프록시 우회를 막는 정책이 적용됩니다.

이 경로는 별도 내구성 작업 큐나 전달 보증으로 문서화되어 있지 않습니다. 수신 서버의 응답 상태에 따른 재시도까지 보장한다고 가정하지 않습니다.

## 보안 근거와 제보

[보안 모델](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/docs/security.md)과 [assurance case](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/docs/assurance-case.md)는 보호하려는 속성, 검증 근거, 남은 한계를 연결합니다. 취약점과 비밀정보는 공개 위키·이슈에 올리지 말고 [보안 정책](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/SECURITY.md)에 따라 비공개로 제보합니다.

구현: [비밀정보 저장](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/crates/clipsync-storage/src/secrets.rs), [경로](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/crates/clipsync-storage/src/paths.rs), [릴레이 키 설정](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/crates/clipsync-relay/src/lib.rs), [웹훅](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/crates/clipsync-relay/src/webhook.rs).
