# 환율 모니터링 웹앱

USD/KRW, CNY/KRW 환율을 확인하고 기준일 대비 등락을 보는 반응형 웹앱입니다.

## GitHub 배포

루트의 **`index.html` 하나만** 올리면 됩니다. (CSS·JS가 파일 안에 포함되어 있습니다.)

1. GitHub 저장소를 만듭니다.
2. `index.html`을 드래그 앤 드롭으로 업로드합니다. (`README.md`는 선택)
3. Settings → Pages → **Deploy from a branch** (`main` / `/ (root)`).

`src` 폴더는 예전 소스 백업이므로 **올리지 않아도** 됩니다.

## 사용

- 앱을 열 때 현재 환율을 조회합니다.
- 기준일을 고른 뒤 **적용**하면 그 날짜 환율이 기준으로 저장되고, 다음 실행 시에도 유지됩니다.

## 환율 데이터

- 현재 환율: [open.er-api.com](https://open.er-api.com)
- 기준일·전일: [Frankfurter](https://frankfurter.dev/) (`api.frankfurter.dev`)
