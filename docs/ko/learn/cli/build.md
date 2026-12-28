# 개발 서버와 빌드

`shop` 루트에서 코드를 수정하는 동안에는 개발 서버를 사용하세요. 파일이 바뀌면 CLI가 다시 빌드하고 앱을 실행합니다.

```sh
spine dev
```

다른 터미널에서 `curl http://localhost:8080/health`로 확인한 뒤 Ctrl+C로 종료하세요. 변경 감지 없이 운영 모드로 실행하려면 `spine run`을 사용합니다.

## 테스트와 실행 파일

`spine test`는 Go 테스트를 실행합니다. `spine check`는 포맷과 vet도 확인합니다. 배포 전에는 정적 계약 검사까지 포함하는 `spine verify`를 사용하세요.

```sh
spine verify
spine build
./bin/shop
```

위 예시는 Linux와 macOS용입니다. `spine build`는 로컬 실행 파일을 생성합니다. Cloud 배포는 별도 명령입니다.

---

[프로젝트 생성과 업데이트](/ko/learn/cli/projects) / [프로젝트 검사와 오류 해결](/ko/learn/cli/checks) / [React CSR과 환경 변수](/ko/learn/cli/frontend) / [Spine Cloud 인증과 배포](/ko/learn/cli/cloud)
