# 아키텍처 개요

ClipSync의 중심은 `clipsync-core`입니다. CLI, 데스크톱 UI, 모바일 바인딩이 이 코어의 페어링·동기화 동작을 공유하고, OS 접근과 네트워크·저장소 처리는 각각의 크레이트에 둡니다.

## 구성 요소

```mermaid
flowchart TB
  subgraph Device["클라이언트 기기"]
    CLI["clipsync CLI"] --> Core["clipsync-core: App / 동기화 엔진"]
    Desktop["데스크톱 UI: egui / eframe"] --> Core
    Mobile["모바일: UniFFI / ClipboardBridge"] --> Core
    Core --> Clipboard["clipsync-clipboard: OS 어댑터"]
    Core --> Storage["clipsync-storage: 설정 / 메타데이터 / 비밀정보"]
    Core --> Crypto["clipsync-crypto: 페어링 / 키 / AEAD / Noise"]
    Core --> Transfer["clipsync-transfer: 청크 / 검증 / staging"]
    Core --> Daemon["clipsync-daemon: 서비스 관리 / 사용자 IPC"]
    Core --> Transport["clipsync-transport: HTTP / WebSocket / TLS"]
  end
  Transport <-->|"HTTPS / WSS"| Relay["clipsync-relay: 인증 / 멤버십 / 암호문 라우팅"]
  Relay <-->|"암호화된 메시지"| Peer["상대 기기"]
  Relay -->|"선택적 메타데이터"| Webhook["외부 웹훅"]
```

도식의 내부 화살표는 주요 호출·이용 관계입니다. 공통 메시지와 한도는 `clipsync-protocol`에 정의되며, 상세 Cargo 의존 관계는 [저장소 구조](Repository-Structure)에 정리했습니다.

## 프로세스와 실행 수명

| 실행 단위 | 책임 | 수명과 상태 |
| --- | --- | --- |
| `clipsync` 명령 | 초기화, 방 생성·참여, 상태·설정 조회, 수동 전송 | 일반 명령은 완료 후 종료합니다. 방 생성은 기본적으로 페어링 대기를 별도 프로세스로 넘깁니다. |
| `clipsync daemon run` | 클립보드 감시, 네트워크 세션, 로컬 IPC | 사용자 로그인 서비스가 실행합니다. 동기화 엔진은 `clipsync-core`에 있습니다. |
| `clipsync-desktop` | 방 생성·참여와 상태를 제공하는 창 | 코어를 호출하고 데몬 상태를 IPC로 조회합니다. 창과 로그인 데몬은 별도 실행 단위입니다. |
| 모바일 앱 | UniFFI API 호출과 호스트 클립보드 연결 | `ClipSyncClient`가 코어를 호출하며, 앱 생명주기와 클립보드 권한은 네이티브 앱이 담당합니다. |
| `clipsync-relay` | 페어링 세션, 토큰 검증, 접속·전달 관리 | 서버 프로세스입니다. 방·멤버십·대기 텍스트는 메모리 상태입니다. |

macOS는 LaunchAgent, Linux는 systemd 사용자 서비스와 데스크톱 autostart, Windows는 로그인 Startup 항목을 사용합니다. 로컬 IPC는 Unix 소켓 또는 Windows named pipe를 이용합니다. 같은 사용자 권한으로 실행되는 프로세스는 로컬 신뢰 경계 안에 있습니다.

## 구조가 나누는 책임

공유 코어를 두면 화면과 CLI마다 페어링·검증 규칙을 다시 구현할 필요가 줄어듭니다. 클립보드 어댑터를 분리하면 OS별 구현과 모바일 콜백을 같은 엔진에 연결할 수 있습니다. 프로토콜 타입을 릴레이와 클라이언트가 공유하므로 메시지 형식과 크기 제한을 한곳에서 확인할 수 있습니다.

릴레이는 암호문 라우팅을 담당하고 파일을 조립하지 않습니다. 그 결과 서버는 내용을 복호화할 필요가 없지만, 전달 시점·접속 정보·라우팅 메타데이터와 서버 가용성은 여전히 신뢰 모델에 포함됩니다. 특히 페어링 코드를 생성하는 릴레이를 신뢰해야 한다는 조건은 [보안과 로컬 저장소](Security-and-Storage)에 설명했습니다.

## 코드 진입점

- [App 파사드](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/crates/clipsync-core/src/lib.rs): 명령과 UI가 호출하는 공개 작업.
- [동기화 엔진](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/crates/clipsync-core/src/engine.rs): 데몬, 송수신 세션, 수신 적용.
- [페어링 조정](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/crates/clipsync-core/src/pairing.rs): 생성자·참여자의 상태 진행과 저장.
- [릴레이 라우터](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/crates/clipsync-relay/src/lib.rs), [WebSocket 처리](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/crates/clipsync-relay/src/ws.rs): HTTP·WS 경계.
- [기존 아키텍처 문서](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/docs/architecture.md): 저장소에서 관리하는 설계 개요.
