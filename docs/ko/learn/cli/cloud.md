# Spine Cloud 인증과 배포

CLI v0.4.7의 실험 기능입니다. 배포 명령은 앱을 생성하거나 기존 앱을 갱신하며 성공하면 공개 URL을 출력합니다. 배포할 프로젝트와 계정을 먼저 확인하세요.

## 1. 로그인

```sh
spine cloud auth login
spine cloud auth status
```

브라우저에서 일회용 코드를 승인합니다. CLI는 시스템 자격 증명 저장소에 세션을 보관하고 필요할 때 갱신합니다. 세션 없이 배포하면 로그인 절차가 시작됩니다.

## 2. 배포 준비

`spine.toml`이 있는 폴더에서 `spine verify`를 실행하세요. CLI는 `CGO_ENABLED=0`으로 Linux ARM64 정적 실행 파일을 빌드합니다. Echo와 net/http에서 프런트엔드를 사용하면 npm 의존성을 먼저 설치하세요. 내장된 정적 파일을 포함해 최대 32 MiB입니다.

공식 배포 API로 실행 파일, SHA-256 체크섬, 요청 ID와 네트워크 어댑터 하드웨어 주소에서 계산한 해시 식별값을 전송할 수 있습니다. React 사용 시 루트 `.env`의 공개 범위도 확인하세요.

## 3. 배포와 상태 확인

```sh
spine deploy
```

기본 동작은 모듈 경로 끝에서 앱 이름을 만들어 같은 이름의 앱을 찾거나 새로 생성하는 것입니다. 기존 앱을 지정하려면 위 명령 대신 `spine deploy --app <app-id>`를 사용하세요. 배포 API는 `--api <https-origin>` 또는 `SPINE_CLOUD_API_URL`로 지정합니다.

요청 ID를 보관하세요. 접수 후 2초마다 최대 2분간 상태를 확인합니다. 대기 시간이 지나면 대시보드를 확인하세요. 전송 결과가 불확실해 재시도할 때는 같은 `--request-id <uuid>`를 사용합니다. 이름 충돌, 계정 한도, 자원 부족은 오류 메시지에 따라 해결하세요.

`spine cloud auth logout`으로 현재 세션을 폐기합니다.

---

[React CSR과 환경 변수](/ko/learn/cli/frontend) / [프로젝트 검사와 오류 해결](/ko/learn/cli/checks)
