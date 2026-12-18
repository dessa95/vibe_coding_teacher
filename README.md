# 선생님을 위한 바이브 코딩 스킬

코딩을 몰라도 Claude Code에게 **말로 요청해서** 수업·담임·연수·행사용 웹앱을 만들고, 고치고, 배포까지 하는 방법을 담은 스킬입니다.

실제로 50여 번의 앱 개발 대화에서 자주 생긴 문제를 미리 막도록 규칙을 정리했습니다. 대표적인 문제는 이런 것들입니다.
- "고쳤다"고 했는데 실제 화면에서는 그대로였다
- 디자인이 허접하거나 AI가 만든 티가 났다
- 클릭할 때마다 느렸다
- GAS 웹앱이 라이브러리로 배포되거나 접근 권한이 바뀌었다
- 큰 개편 뒤에 기존 기능이 사라졌다
- 영어로 답하거나 설명이 너무 어려웠다

> **처음이신가요?** [사용법 PDF](docs/바이브코딩_사용법.pdf)부터 보세요.

## 가장 쉬운 시작: 채팅창에 한 줄 붙여 넣기

**AI 에이전트** (Claude Code, Codex, Gemini CLI)를 쓰신다면:
```
https://da.gd/vibesetup 를 읽고 그대로 설치해 줘
```
AI가 스킬을 내려받아 설치하고, 바탕화면에 `AI앱개발` 작업 폴더를 만들고, 몇 가지 질문으로 내 환경 파일까지 만들어 줍니다. 중간에 "허용할까요?" 창이 뜨면 허용을 누르세요.

**채팅 AI** (ChatGPT, Gemini, Claude 웹·앱)를 쓰신다면, 새 대화를 열 때마다:
```
https://da.gd/vibechat 를 읽고, 이 대화에서는 그 규칙대로 나를 도와줘. 다 읽었으면 어떤 앱을 만들고 싶은지 물어봐 줘.
```
매번 붙여 넣기 번거로우면 GPT·Gem으로 만들어 두세요 → [for-other-ai](for-other-ai/README.md)

## 이 스킬이 하는 일
- 한국어로, 초보자 눈높이로, 클릭 순서대로 안내합니다.
- 새 앱은 계획부터 제안하고, 컨펌을 받은 뒤 단계별로 만듭니다.
- 번호 목록으로 보낸 수정 요청을 하나도 빠뜨리지 않고 처리합니다.
- 배포된 실제 화면에서 확인한 뒤, 번호별 표로 결과를 보고합니다.
- GAS 웹앱 설정과 배포 주소를 유지합니다.
- 비밀번호와 API 키를 코드에 쓰지 않습니다(스크립트 속성 사용).
- 학생 정보는 무작위 번호표(UID)로 연결하고 이름·학번·연락처는 암호화해 둡니다. 화면은 그대로, 시트 파일에서만 가려집니다.
- HANDOFF.md로 다음 세션에서 바로 이어 갈 수 있게 합니다.

## 직접 설치하고 싶다면 (Claude Code)

### 방법 1: 플러그인으로 설치 (추천, 업데이트가 쉬움)
Claude Code 창에서 아래 두 줄을 차례로 입력합니다.
```
/plugin marketplace add dessa95/vibe_coding_teacher
/plugin install vibe-coding@teacher-vibe-coding
```
설치한 뒤 Claude Code를 다시 열면 적용됩니다. 나중에 새 버전이 나오면 `/plugin marketplace update teacher-vibe-coding`으로 받습니다.

### 방법 2: 폴더 복사
1. 이 페이지 위쪽 초록색 **Code** 버튼 → **Download ZIP**
2. 압축을 풀고 `plugins/vibe-coding/skills/vibe-coding-app` 폴더를 통째로 복사
3. 아래 위치에 붙여 넣기 (폴더가 없으면 새로 만들기)
   - Windows: `C:\Users\<사용자 이름>\.claude\skills\`
   - Mac: `~/.claude/skills/`

### claude.ai(웹·앱)에서 쓰려면
`vibe-coding-app` 폴더를 zip으로 압축한 뒤, claude.ai 설정의 스킬 메뉴에서 업로드합니다. (claude.ai에서는 clasp 배포처럼 내 컴퓨터에서 명령을 실행하는 부분은 동작하지 않습니다. 기획·설명 용도로 쓰세요.)

## 처음 한 번: 내 환경 적어 두기
학교, 시정표, 관리자 아이디, 쓰는 기기처럼 **사람마다 다른 정보**는 스킬 안에 넣지 않고 따로 적어 둡니다. 학교를 옮기면 이 파일만 고치면 됩니다.

1. `plugins/vibe-coding/skills/vibe-coding-app/references/my-context.template.md`를 엽니다.
2. 내용을 채워서 `my-context.md`라는 이름으로 저장합니다.
   - Windows: `C:\Users\<사용자 이름>\.claude\my-context.md`
   - Mac: `~/.claude/my-context.md`
3. **비밀번호와 API 키는 이 파일에도 적지 마세요.** 앱마다 스크립트 속성에 직접 넣습니다. 방법은 스킬이 클릭 순서대로 알려 줍니다.

Claude Code에게 "my-context 템플릿 보고 내 환경 파일 만드는 거 도와줘"라고 하면 질문하면서 같이 채워 줍니다.

## 각자 준비해야 하는 것
| 무엇 | 언제 필요 | 어디서 |
|---|---|---|
| 구글 계정 | 항상 | — |
| Apps Script API 켜기 | clasp 배포 | script.google.com/home/usersettings |
| Node.js + clasp | clasp 배포 | nodejs.org 설치 후 `npm install -g @google/clasp` |
| Gemini API 키 | AI 기능 | aistudio.google.com |
| NEIS 인증키 | 급식·학사일정 | open.neis.go.kr |
| Firebase 프로젝트 | 실시간·설치형 앱 | console.firebase.google.com |

모두 무료로 시작할 수 있습니다. 키와 프로젝트는 **반드시 본인 계정으로** 만드세요. 다른 사람의 키를 빌려 쓰면 그 사람 한도가 줄고 데이터가 섞입니다.

## 이렇게 말해 보세요
- "우리 반 자리 배치 앱 만들고 싶어. 계획부터 세워 줘."
- "HANDOFF 읽고 이어서 개발해 줘. 1. … 2. … 3. … 수정하고 배포까지 해 줘."
- "이 엑셀 양식이랑 똑같이 출력되는 상담 기록 앱 만들어 줘."
- "수업 시간에 학생 30명이 동시에 쓸 퀴즈 앱 만들고, 30명 접속 시뮬레이션도 해 줘."
- "이 앱 다른 선생님께 나눠 주고 싶어. 배포본 만들어 줘."

## 파일 구성
```
plugins/vibe-coding/skills/vibe-coding-app/
├─ SKILL.md                      ← 핵심 규칙
└─ references/
   ├─ gas-clasp.md               ← GAS 웹앱 구조, clasp 배포, 단축 URL
   ├─ firebase-realtime.md       ← Firebase 실시간 연동, PWA 설치형 앱
   ├─ secrets-and-login.md       ← 비밀값, 관리자 로그인(한/영 실수 허용), 키 발급
   ├─ student-privacy.md         ← 학생 개인정보: 무작위 UID, 칸 암호화, 복구 열쇠, 옛 시트 옮기기
   ├─ design-guide.md            ← AI 티 안 나는 디자인 기준
   ├─ verify-checklist.md        ← 배포 전후 확인 체크리스트
   ├─ handoff-template.md        ← HANDOFF.md 양식
   ├─ share-checklist.md         ← 내 앱을 다른 선생님께 나눠 줄 때
   └─ my-context.template.md     ← 내 환경 적는 양식
```

## 고쳐 쓰기
이 스킬은 자유롭게 고쳐 쓰셔도 됩니다. 우리 학교나 내 방식에 맞는 규칙은 스킬 본문보다 `my-context.md`에 적는 편이 업데이트를 받을 때 편합니다.
