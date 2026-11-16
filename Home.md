# ClipSync 기술 위키

ClipSync는 macOS·Linux·Windows 사이에서 텍스트, 이미지, 파일을 동기화하는 종단간 암호화 클립보드 도구입니다. 이 위키는 현재 Rust 구현의 구조와 동작을 처음 읽는 개발자를 위한 안내서입니다.

## 읽는 순서

| 문서 | 알 수 있는 내용 |
| --- | --- |
| [아키텍처 개요](Architecture) | 클라이언트·공유 코어·릴레이의 역할과 실행 경계 |
| [저장소 구조](Repository-Structure) | 12개 크레이트, 디렉터리, 기능별 코드 진입점 |
| [페어링과 동기화](Pairing-and-Sync) | 코드 기반 페어링, 암호화 전송, 수신·재연결 흐름 |
| [보안과 로컬 저장소](Security-and-Storage) | 신뢰 모델, 키와 토큰의 저장 위치, 현재 보장 범위 |
| [개발과 테스트](Development-and-Testing) | 빌드, 테스트, 회귀 검증, 커버리지와 CI |
| [릴레이 운영](Relay-Operations) | TLS 구성, 메모리 상태, 재시작과 관측 방법 |

## 전체 흐름

사용자가 두 기기를 페어링하면 각 클라이언트가 로컬에서 키를 보관합니다. 이후 클라이언트 코어가 클립보드 변경을 감지하고 내용을 암호화해 WebSocket 릴레이로 보냅니다. 상대 기기는 수신 내용을 검증·복호화한 뒤 자신의 클립보드나 inbox에 적용합니다. 릴레이에는 라우팅 메타데이터와 암호문이 보입니다.

CLI와 데스크톱은 같은 로컬 저장소 및 사용자 데몬을 사용합니다. 모바일은 이 저장소의 UniFFI 라이브러리를 통해 코어를 호출하며, Swift/Kotlin 앱과 기기별 클립보드 처리는 별도 저장소에 있습니다.

## 문서의 기준

- 기준 소스: [master의 검토 커밋 `76c63f9`](https://github.com/Jeon1691/clipsync/commit/76c63f9eeb376edb7259b9c9962c6eeb1a78c858), 2026-11-16.
- 크레이트 버전은 `0.2.0`, 최소 Rust 버전은 `1.95`입니다. 이 기준에는 v0.2.0 릴리스 이후 병합된 수정도 포함됩니다.
- 상세 API·필드·오류는 저장소의 [인터페이스 명세](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/docs/interfaces.md)를 함께 읽어 주세요.
- 기능을 바꿀 때는 관련 위키 설명·도식과 저장소의 `docs/` 문서를 함께 검토합니다. 위키는 별도 Git 저장소이며 자동 동기화되지 않습니다.

## 프로젝트 링크

[소스 저장소](https://github.com/Jeon1691/clipsync) · [설치와 사용법](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/README.md) · [릴리스](https://github.com/Jeon1691/clipsync/releases) · [기여 안내](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/CONTRIBUTING.md) · [비공개 취약점 제보](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/SECURITY.md)
