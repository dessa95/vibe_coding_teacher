# ChatGPT·Gemini·Codex에서 쓰기

**가장 쉬운 방법**: 새 대화에 아래 문장을 붙여 넣으세요.
```
https://da.gd/vibechat 를 읽고, 이 대화에서는 그 규칙대로 나를 도와줘. 다 읽었으면 어떤 앱을 만들고 싶은지 물어봐 줘.
```
에이전트(Codex, Gemini CLI)는 `https://da.gd/vibesetup 를 읽고 그대로 설치해 줘` 한 줄이면 됩니다.

같은 규칙을 어떤 AI에서도 쓸 수 있게 형태별로 준비했습니다. 메뉴 이름은 서비스 업데이트로 조금씩 바뀔 수 있습니다.

## 어떤 걸 쓰면 되나요?

| 쓰는 AI | 방식 | 쓸 파일 |
|---|---|---|
| Claude Code | 스킬(플러그인) | 저장소 맨 앞 README 참고 |
| Codex CLI (OpenAI) | 스킬 폴더 복사 | `plugins/vibe-coding/skills/vibe-coding-app` 폴더 |
| Gemini CLI (Google) | 스킬 폴더 복사 | 같은 폴더 |
| ChatGPT 웹·앱 | GPT 만들기 또는 프로젝트 | `chat-instructions.md` |
| Gemini 웹·앱 | Gem 또는 스킬 | `chat-instructions.md` |
| 무료 ChatGPT 맞춤 설정 | 맞춤형 지침 | `chat-instructions-short.md` (1,500자 이내) |

**코딩 도구(Claude Code, Codex, Gemini CLI)**는 AI가 내 컴퓨터에서 직접 파일을 만들고 배포까지 합니다.
**채팅 AI(ChatGPT, Gemini 웹)**는 AI가 코드를 만들어 주고, 선생님이 Apps Script 편집기에 붙여 넣어 배포합니다. 처음 시작하기에는 채팅 AI가 쉽고, 앱이 커지면 코딩 도구가 훨씬 편합니다.

## Codex CLI / Gemini CLI
두 도구 모두 `SKILL.md` 형식의 스킬 폴더를 읽습니다.
1. 저장소에서 **Code → Download ZIP**으로 내려받아 압축을 풉니다.
2. `plugins/vibe-coding/skills/vibe-coding-app` 폴더를 통째로 복사해 아래 위치에 붙여 넣습니다(폴더가 없으면 만들기).
   - 공통(Codex, Gemini CLI 모두): `C:\Users\<사용자 이름>\.agents\skills\` (Mac: `~/.agents/skills/`)
   - Gemini CLI만 쓸 때: `~/.gemini/skills/`도 됩니다.
3. 도구를 다시 실행하고 "앱 만들고 싶어"처럼 말하면 스킬이 적용됩니다. 적용되지 않으면 "vibe-coding-app 스킬을 써서 진행해 줘"라고 말합니다.
4. 내 환경 파일 `my-context.md`는 `~/.agents/my-context.md`에 두면 됩니다.

## ChatGPT
### 방법 A: 나만의 GPT 만들기 (유료 요금제)
1. chatgpt.com → 왼쪽 **GPT** → **만들기** → **구성(Configure)** 탭
2. 이름: 예) "앱 만들기 도우미"
3. **지침(Instructions)** 칸에 `chat-instructions.md` 내용을 통째로 붙여 넣기 (8,000자 이내라 들어갑니다)
4. (선택) **지식(Knowledge)**에 `my-context.md`와 `references` 폴더의 md 파일들을 올리기
5. 오른쪽 위 **만들기** → 공개 범위 "나만" 또는 "링크가 있는 사용자"
   - "링크가 있는 사용자"로 하면 다른 선생님들께 링크만 주면 됩니다.

### 방법 B: 프로젝트
1. 왼쪽 **프로젝트** → 새 프로젝트
2. 프로젝트 설정의 **지침**에 `chat-instructions.md` 붙여 넣기
3. 파일에 `my-context.md` 올리기

### 방법 C: 무료 계정
설정 → 개인 맞춤 설정 → 맞춤형 지침에 `chat-instructions-short.md`를 붙여 넣습니다.

## Gemini
### 방법 A: Gem 만들기 (학교 계정 등)
1. gemini.google.com → 왼쪽 **Gem** → **새 Gem**
2. 이름 입력, **안내(Instructions)** 칸에 `chat-instructions.md` 붙여 넣기
3. (선택) **지식**에 `my-context.md`와 `references` 폴더 파일 올리기
4. 저장. 공유 버튼으로 다른 선생님께 링크를 줄 수 있습니다.

### 방법 B: 스킬 (개인 구글 계정)
개인 계정은 2026년 11월부터 Gem이 스킬로 바뀌고 있습니다. Gemini 웹에서 스킬을 새로 만들고, 안내 칸에 `chat-instructions.md`를 붙여 넣거나 `vibe-coding-app` 폴더 파일을 올립니다.

## 채팅 AI에서 내 정보 알려 주기
`my-context.md`를 지식 파일로 올리지 않았다면, 지침 맨 끝에 아래처럼 덧붙이세요. 비밀번호와 API 키는 적지 마세요.
```
[내 정보]
- 학교: ○○고등학교 / 담당: 2학년 담임, 사회
- 시정표: 1교시 8:40 시작, 점심 12:20~13:10
- 관리자 아이디: (내 아이디)
- 확인하는 기기: 학교 PC, 아이패드
```
