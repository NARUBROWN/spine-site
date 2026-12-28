# 프로젝트 생성과 업데이트

이 가이드에서는 CLI v0.4.7로 `shop`을 만들고 HTTP 요청으로 실행을 확인합니다. Go 1.25.5 이상과 PATH에 등록된 Go 실행 파일 디렉터리가 필요합니다.

```sh
go install github.com/NARUBROWN/spine-cli/cmd/spine@v0.4.7
spine version
spine new shop --module example.com/shop --channel main --no-interactive
cd shop
spine dev
```

다른 터미널에서 `curl http://localhost:8080/health`를 실행하면 `{"status":"ok"}`가 반환됩니다. Ctrl+C로 서버를 종료하세요.

## 채널과 레이아웃

기본 레이아웃은 `layered-v1`입니다. 기존 프로젝트에 layout이 없으면 legacy 규칙을 적용합니다. `--interactive`로 플랫폼을 선택하거나 `--no-interactive`와 옵션을 조합하세요.

정식 CLI는 `main`, RC는 `rc`, Preview와 로컬 개발 빌드는 `preview`를 기본으로 선택합니다. `--channel`이 우선합니다. `spine.toml`에는 선택한 채널이, `go.mod`에는 실제 버전이 기록됩니다.

## 의존성 갱신

```sh
spine update --dry-run
spine update
go list -m github.com/NARUBROWN/spine
spine verify
```

계획을 검토한 뒤 적용합니다. `update`는 기존 채널을 유지하며 `go.mod`와 `go.sum`을 갱신합니다. CLI와 앱 소스는 그대로 둡니다. 이전 `platform-contracts-preview` 레시피에 `dependency_channel`이 없으면 preview로 해석합니다.

## fasthttp (Preview) {#fasthttp}

```sh
spine new fast-test --module example.com/fast-test --platform fasthttp --channel preview --no-interactive --dry-run
```

별도 작업 폴더에서 실행하세요. CLI v0.4.7에서 fasthttp는 실험 기능입니다. Go 1.26 이상이 필요하고 대화형 목록에서도 선택할 수 있습니다. WebSocket 업그레이드와 프런트엔드 정적 서버 통합은 지원하지 않습니다. `--dry-run`은 임시 앱을 검증하며 실제 생성하려면 이 옵션을 빼세요.

---

[코드 생성과 라우트 등록](/ko/learn/cli/generate) / [버전 현황](/ko/community/versions) / [CLI v0.4.6에서 v0.4.7로](/ko/learn/cli/migration)
