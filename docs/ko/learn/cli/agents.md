# AI 에이전트와 자동화

설치된 CLI가 지원하는 기능과 프로젝트 구성을 JSON으로 확인한 뒤 변경 계획을 검토합니다.

```sh
spine capabilities --json
spine schema --json
spine context --json
spine inspect --json
```

`capabilities`는 기능의 안정성과 한계, `schema`는 인자와 옵션 및 부작용, `context`는 에이전트용 정보, `inspect`는 프로젝트 분석 결과를 제공합니다. 종료 코드와 `ok`를 확인하고 `result`를 읽으세요.

## 변경 계획 검토

```sh
spine g domain product --field name:string --dry-run --json
```

`result.changes`와 `result.diff`를 검토합니다. 적용할 때 아래 자리표시자를 같은 계획의 `result.base_hash`로 바꾸세요. 해시가 달라졌다면 새 계획을 확인합니다.

```sh
spine g domain product --field name:string --if-match "<base_hash>" --json
spine contract check --json
spine verify
```

## WebSocket JSON

```sh
spine contract probe --json
```

`WEBSOCKET_RUNTIME_REGISTRATION_UNOBSERVABLE`는 공개 등록 API에서 `r.WS` 콜백을 볼 수 없다는 경고입니다. `ok=true`여도 `registration_parity_complete=false`라면 `unobserved_websockets`에 나온 경로에 직접 연결해 송수신을 확인하세요.

---

[코드 생성과 라우트 등록](/ko/learn/cli/generate) / [프로젝트 검사와 오류 해결](/ko/learn/cli/checks)
