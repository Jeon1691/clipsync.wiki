# 개발과 테스트

## 빌드와 실행

최소 Rust 버전은 1.95입니다. 저장소는 stable 툴체인을 선택하므로 설치된 stable 버전도 요구 사항에 맞아야 합니다. 아래 명령은 저장소 루트에서 실행합니다.

```sh
cargo build --workspace --locked
cargo run -p clipsync-cli -- --help
cargo run -p clipsync-desktop
```

Linux의 데스크톱·클립보드 빌드에는 GTK·Wayland·X11·폰트 개발 라이브러리가 필요합니다. 배포판별 설치와 headless 실행은 [테스트 문서](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/docs/testing.md) 및 [CI 구성](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/.github/workflows/ci.yml)을 확인합니다.

모바일 네이티브 앱은 별도 저장소에서 빌드합니다. UniFFI 0.32.2의 생성 바인딩과 네이티브 라이브러리를 같은 코어 소스로 맞춰야 합니다. [모바일 개발](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/docs/mobile.md)에 연결 절차가 있습니다.

## 로컬 검증

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked -- --test-threads=1
python3 -m unittest discover -s scripts/tests
python3 scripts/check-regressions.py --verify-tests
```

Linux headless 테스트는 필요한 패키지를 설치한 뒤 Rust 테스트 명령 앞에 `xvfb-run -a`를 붙입니다. 일반 로컬 테스트는 private pasteboard나 격리 어댑터를 사용합니다. `CLIPSYNC_TEST_HOST_CLIPBOARD=1`·`CLIPSYNC_TEST_DISPOSABLE_HOST=1`은 실제 호스트 클립보드·전경 명령을 사용하는 폐기 가능한 CI 세션용이므로 개인 작업 환경의 기본값으로 설정하지 않습니다.

페어링과 릴레이 E2E의 병렬 부하 재현은 다음 도구를 사용합니다. 전체 E2E 바이너리를 세 복사본으로 실행하고 공통 제한 시간 안에 끝나는지 확인하며 보고서와 로그를 남깁니다.

```sh
python3 scripts/test-pairing-concurrency.py
```

## 검증의 층

| 검사 | 검증하는 경계 |
| --- | --- |
| 3개 OS workspace CI | 현재 플랫폼에서 활성화된 Rust 동작, OS별 서비스·클립보드 경로 |
| MSRV 검사 | Rust 1.95와의 빌드 호환성 |
| 계약·회귀 테스트 | 직렬화·암호화 벡터, 자격 증명 마이그레이션, 경로·프로토콜 오류 |
| 제품 커버리지 | Linux·macOS에서 실행한 제품 소스의 line·region·branch |
| 퍼징·AddressSanitizer | 도달한 프로토콜·AEAD·네이티브 경로의 비정상 입력과 메모리 문제 |
| 의존성 검사 | 취약점·유지 상태, vendor 출처·패치 범위와 upstream 테스트 |
| 재현 빌드·릴리스 검증 | 빌드 재구성, 체크섬·서명·출처 증거 |
| CodeQL·Scorecard | 코드 분석과 저장소 공급망·운영 설정 |

컴파일 성공만으로 실제 GUI·모바일 기기 동작이 검증되지는 않습니다. Windows 전용 경로와 Swift/Kotlin 앱, OS·외부 네이티브 라이브러리는 Linux·macOS Rust 커버리지 결과에 포함되지 않습니다.

## 커버리지 기준

현재 CI는 각 Linux·macOS 측정에서 제품 **line·region 90% 이상, branch 85% 이상**을 요구합니다. 12개 제품 크레이트를 측정하며 데스크톱·모바일 Rust 소스도 분모에 남깁니다. 인라인 테스트 코드만 nightly 측정에서 제외하고 테스트 자체는 실행합니다.

측정 도구는 `cargo-llvm-cov 0.9.1`과 `nightly-2026-11-11`입니다. nightly는 branch 계측용이며 제품 최소 툴체인과 구분합니다. 정확한 재현 명령은 [테스트·커버리지 명세](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/docs/testing.md)에 있습니다. 도구·OS·cfg와 분모를 맞춘 결과끼리 비교합니다.

Actions의 `workspace-coverage-linux`, `workspace-coverage-macos` 아티팩트에는 HTML, `lcov.info`, `summary.json`, `summary.txt`가 포함됩니다. 누락된 분기와 실패 지점을 확인한 뒤 실제 동작을 검증하는 테스트를 추가합니다.

## 회귀 검증과 문서 갱신

결함을 고치면 원래 실패 조건을 재현하는 테스트를 만들고 `docs/regressions.json`과 회귀 감사 문서를 갱신합니다. 회귀 결함 커버리지와 제품 소스 커버리지는 서로 다른 지표입니다. 기준 커밋의 회귀 원장은 **61/107, 57.01%**이며 실행·시간 조건 때문에 결정적으로 입증하지 못한 항목은 충족으로 계산하지 않습니다.

프로토콜을 바꾸면 양쪽 클라이언트와 릴레이, 키·토큰 저장을 바꾸면 레거시 마이그레이션, 의존성을 바꾸면 root·fuzz·vendor 그래프를 함께 검토합니다. 공개 인터페이스를 바꿀 때는 `docs/interfaces.md`와 관련 위키의 설명도 갱신합니다.

근거: [워크플로 목록](https://github.com/Jeon1691/clipsync/tree/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/.github/workflows), [커버리지 구성](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/.github/workflows/coverage.yml), [회귀 감사](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/docs/regression-audit.md), [회귀 원장](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/docs/regressions.json), [병렬 검증 도구](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/scripts/test-pairing-concurrency.py).
