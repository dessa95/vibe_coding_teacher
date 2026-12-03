# GAS 웹앱 + clasp 배포

## 기본 파일 구조
작은 앱:
```
프로젝트/
├─ appsscript.json   ← 웹앱 설정 (꼭 확인)
├─ Code.gs           ← 서버 코드
├─ Index.html        ← 화면 뼈대
├─ Style.html        ← CSS
├─ Script.html       ← 화면 JS
├─ .clasp.json       ← scriptId (배포본에 넣지 않음)
└─ HANDOFF.md        ← 인수인계
```
큰 앱은 Vite로 한 파일(`index.html`)로 빌드한 뒤 GAS에 올린다.

## appsscript.json (라이브러리로 배포되는 사고 막기)
```json
{
  "timeZone": "Asia/Seoul",
  "runtimeVersion": "V8",
  "exceptionLogging": "STACKDRIVER",
  "webapp": {
    "executeAs": "USER_DEPLOYING",
    "access": "ANYONE_ANONYMOUS"
  }
}
```
- `webapp` 항목이 없으면 배포가 **라이브러리**가 된다.
- `access` 값:
  - `ANYONE_ANONYMOUS` = "모든 사용자" (로그인 없이 링크만 있으면 접속, 학생용 기본값)
  - `ANYONE` = "Google 계정이 있는 모든 사용자" (로그인 필요)
  - `MYSELF` = 나만
- 기존 앱을 고칠 때는 **원래 값을 바꾸지 않는다.**

## 배포 순서
```bash
clasp push                                  # 코드 올리기
clasp deployments                           # 기존 배포 ID 확인 (AKfycb...)
clasp deploy -i <기존 배포 ID> -d "변경 요약"   # 같은 URL로 새 버전 배포
```
- `clasp deploy`를 `-i` 없이 실행하면 **새 배포(새 URL)**가 생긴다. 하지 않는다.
- 배포 ID는 HANDOFF.md에 "기존 배포 ID를 쓸 것"이라고만 적고, 실제 값은 `clasp deployments`로 그때그때 확인한다.
- 배포 뒤 웹앱 URL(`https://script.google.com/macros/s/<배포ID>/exec`)을 열어 확인한다.
- Windows에서 clasp가 없으면 `npm install -g @google/clasp`. 처음 한 번 `clasp login`은 선생님이 직접 한다(브라우저에서 구글 계정 선택 → 허용).

## 처음 배포할 때 선생님이 할 일 (안내 예시)
1. https://script.google.com/home/usersettings 접속 → "Google Apps Script API"를 **사용**으로 바꾸기
2. 터미널에서 `clasp login` → 열린 브라우저에서 내 구글 계정 선택 → "허용"
3. 첫 배포 후 웹앱 주소를 열면 "권한 검토" 창이 뜸 → 내 계정 선택 → "고급" → "(안전하지 않음)으로 이동" → "허용"
   - 내가 만든 앱이라 뜨는 경고라고 쉬운 말로 설명한다.

## 자주 생기는 문제
| 증상 | 원인 | 해결 |
|---|---|---|
| 라이브러리로 배포됨 | `webapp` 항목 없음 | 위 manifest로 고치고 재배포 |
| 학생이 로그인하라고 뜸 | `access`가 `ANYONE` | `ANYONE_ANONYMOUS`로 (원래 설정이 그랬다면) |
| 고쳤는데 그대로 | 브라우저 캐시, 또는 `/dev` 주소를 봄 | `/exec` 주소로, 새로고침(Ctrl+Shift+R) |
| setup 함수가 안 보임 | 편집기 함수 목록에 없는 파일 | 편집기 위쪽 함수 선택 칸에서 `setup` 고르고 ▶ 실행, 위치를 그림처럼 단계별로 안내 |
| 느림 | `google.script.run` 왕복 | 호출 묶기, 캐시(CacheService), Firebase |

## 단축 URL + QR
- 단축: `https://da.gd/s?url=<인코딩된 주소>` 를 호출하면 짧은 주소가 텍스트로 돌아온다(GAS에서는 `UrlFetchApp`).
- 원하는 이름을 쓰려면 `&shorturl=원하는이름`. 이미 쓰인 이름이면 실패하므로 결과를 꼭 열어 확인한다.
- QR: 화면에서 직접 그리는 작은 라이브러리(예: qrcode.js)를 쓰거나, 단축 주소를 QR로 만들어 인쇄용으로도 제공한다.
- 단축 주소를 만들었다고 보고하기 전에 **그 주소로 실제 접속**해 본다.
