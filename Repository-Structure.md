# 저장소 구조

루트 `Cargo.toml`은 제품 크레이트 12개를 포함하는 Rust workspace입니다. `vendor/*`는 workspace 멤버에서 제외하고 로컬 의존성 패치로 연결합니다.

## 디렉터리 지도

```text
clipsync/
├── Cargo.toml / Cargo.lock       제품 workspace와 잠금 파일
├── crates/                      공유 라이브러리와 실행 파일
├── docs/                        프로토콜·보안·테스트·운영의 상세 명세
├── scripts/                     검증, 패키징, 설치와 운영 보조 도구
│   └── tests/                   Python 도구의 검증
├── fuzz/                        별도 manifest/lockfile과 fuzz targets
├── vendor/                      출처와 변경 범위를 기록한 호환성 패치
├── packaging/                   OS별 배포·패키지 자료
├── deploy/                      자체 호스팅 구성
└── .github/workflows/            CI·보안·커버리지·릴리스 자동화
```

## 크레이트별 역할

아래의 의존 관계는 각 manifest의 일반 `dependencies`에 선언된 프로젝트 내부 크레이트입니다. 외부 라이브러리와 테스트 전용 의존성은 생략했습니다.

| 크레이트 | 역할 | 직접 의존하는 내부 크레이트 (`clipsync-` 생략) |
| --- | --- | --- |
| `clipsync-protocol` | ID, JSON 제어 메시지, 바이너리 프레임, 한도 | 없음 |
| `clipsync-crypto` | SPAKE2, 키 파생, AES-GCM, Noise, 장치 키 | protocol |
| `clipsync-storage` | 로컬 경로, 설정, 방·기기 기록, 비밀정보 | crypto, protocol |
| `clipsync-clipboard` | 텍스트·이미지·파일의 공통 모델과 OS 어댑터 | protocol |
| `clipsync-transport` | HTTP·WebSocket 클라이언트와 TLS 검증 | protocol |
| `clipsync-transfer` | 분할·재조립, manifest 검증, 안전한 수신 파일 저장 | crypto, protocol |
| `clipsync-daemon` | 사용자 서비스 설치·제거, PID와 로컬 IPC | protocol, storage |
| `clipsync-core` | App API, 페어링, 동기화, 반복 전송 방지 | clipboard, crypto, daemon, protocol, storage, transfer, transport |
| `clipsync-cli` | `clipsync` 명령 파싱과 출력 | clipboard, core, daemon, protocol, storage |
| `clipsync-desktop` | egui/eframe 데스크톱 창 | core, daemon, storage |
| `clipsync-mobile` | UniFFI API와 호스트 클립보드 연결 | clipboard, core, protocol, storage |
| `clipsync-relay` | Axum 기반 HTTP·WS 서버와 라우팅 | protocol |

## 기능을 바꿀 때 읽을 곳

| 작업 | 우선 확인할 파일 |
| --- | --- |
| 명령 인자·출력 | `crates/clipsync-cli/src/cli.rs`, `main.rs`, `output.rs` |
| 페어링 실패·시간 초과 | `crates/clipsync-core/src/pairing.rs`, `crates/clipsync-relay/src/state.rs`, `ws.rs` |
| 동기화·재연결·반복 전송 | `crates/clipsync-core/src/engine.rs`, `loop_guard.rs` |
| 전송 형식·크기 제한 | `crates/clipsync-protocol/src/messages.rs`, `chunk.rs`, `limits.rs` |
| 암호화 호환성 | `crates/clipsync-crypto/src/`, `crates/clipsync-crypto/tests/wire_contract.rs` |
| 파일 경로·수신 재조립 | `crates/clipsync-transfer/src/`, 해당 크레이트의 `tests/` |
| 자격 증명·마이그레이션 | `crates/clipsync-storage/src/secrets.rs`, `store.rs`, `config.rs` |
| OS 클립보드 | `crates/clipsync-clipboard/src/` |
| 서비스·IPC | `crates/clipsync-daemon/src/service.rs`, `ipc.rs` |
| 모바일 브리지 | `crates/clipsync-mobile/src/lib.rs`, `docs/mobile.md` |
| 릴레이 TLS·웹훅 | `crates/clipsync-relay/src/transport.rs`, `webhook.rs` |

## 별도 그래프와 외부 저장소

`fuzz/`는 자체 Cargo manifest와 잠금 파일을 가집니다. 제품 의존성을 수정하면 제품뿐 아니라 fuzz 그래프의 호환성도 확인합니다. `vendor/`의 로컬 패치는 원본 출처·해시·변경 범위·제거 조건을 기록하고 별도 검사로 검증합니다.

iOS·Android 앱은 이 저장소의 디렉터리가 아닙니다. [iOS 저장소](https://github.com/Jeon1691/clipsync-ios), [Android 저장소](https://github.com/Jeon1691/clipsync-android)에서 네이티브 UI를 관리하고 `clipsync-mobile`에서 생성한 바인딩과 라이브러리를 사용합니다.

근거: [workspace manifest](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/Cargo.toml), [전체 crates](https://github.com/Jeon1691/clipsync/tree/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/crates), [vendor 관리 정책](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/vendor/README.md), [의존성 갱신 기록](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/docs/dependency-updates.md).
