# React CSR과 환경 변수

Echo 앱에 React 화면을 추가합니다. Go와 Node.js, npm을 준비하고 새 작업 폴더에서 시작하세요.

```sh
spine new portal --module example.com/portal --frontend react --channel main --no-interactive --skip-install
cd portal
npm --prefix frontend install
go mod tidy
```

`--skip-install`은 설치와 빌드를 생략합니다. `--frontend-root web`으로 폴더를 바꾸면 npm 명령의 경로도 web으로 맞추세요. 기본 출력은 `bin/frontend`, API 접두사는 `/api`입니다.

## .env

::: warning

루트 `.env`에 선언한 값은 브라우저 번들에 포함될 수 있습니다. 공개 가능한 값만 두세요. DB 암호, 비밀 키, 토큰은 서버 전용 설정으로 분리하세요.
:::

`spine.toml` 옆의 `.env`에 다음 한 줄을 추가합니다.

```dotenv
API_URL=/api
```

`frontend/src/main.tsx`의 import 아래에 다음 코드를 추가하세요.

```ts
console.log(import.meta.env.API_URL)
```

`spine dev`를 실행하고 `http://localhost:8080/`의 브라우저 콘솔에서 `/api`를 확인합니다. 파일 생성, 수정, 삭제 시 자동으로 다시 빌드되며 새로고침하면 변경을 확인할 수 있습니다.

## Build

루트 파일에 선언한 이름만 읽고 같은 이름의 프로세스 환경 변수가 우선합니다. 접두사는 필요 없습니다. 값은 문자열이고 없는 키는 `undefined`입니다. `frontend/.env`와 `.env.*`는 읽지 않습니다. 서버 환경 변수는 앱이 관리합니다.

`spine run`, `spine build`, `spine deploy`는 빌드 시점의 값을 사용합니다. 값을 변경한 후 다시 빌드하세요.

---

[보안 설정](/ko/reference/security-configuration) / [Spine Cloud 인증과 배포](/ko/learn/cli/cloud)
