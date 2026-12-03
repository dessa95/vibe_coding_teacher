# 설치 안내 (AI 에이전트가 읽고 실행하는 문서)

> 선생님이 이 문서를 주며 "설치해 줘"라고 했다면, 너(AI 코딩 에이전트: Claude Code, Codex CLI, Gemini CLI 등)가 아래 순서대로 직접 설치한다.
> 선생님은 코딩을 잘 모른다. **모든 안내는 쉬운 한국어로** 하고, 명령어는 네가 실행한다. 선생님에게 명령어를 치라고 하지 않는다.
> 실행 권한(허용)을 물어야 하는 도구라면 처음에 "중간에 '허용할까요?' 창이 뜨면 허용을 눌러 주세요"라고 한 번 알려 준다.

## 0. 시작 인사
선생님에게 한 줄로 알린다: "바이브 코딩 스킬을 설치하고, 앱을 만들 작업 폴더를 준비하겠습니다. 3~5분 걸립니다."

## 1. 내가 어떤 도구인지 확인하고 설치 위치 정하기
| 도구 | 스킬 설치 위치 | 개인 설정 파일 위치 |
|---|---|---|
| Claude Code | `~/.claude/skills/vibe-coding-app/` | `~/.claude/my-context.md` |
| Codex CLI | `~/.agents/skills/vibe-coding-app/` | `~/.agents/my-context.md` |
| Gemini CLI | `~/.agents/skills/vibe-coding-app/` (안 읽히면 `~/.gemini/skills/vibe-coding-app/`에도 복사) | `~/.agents/my-context.md` |
| 기타 에이전트 | 그 도구의 사용자 스킬 폴더. 모르면 `~/.agents/skills/` | `~/.agents/my-context.md` |

- `~`는 사용자 홈 폴더다. Windows는 `C:\Users\<사용자 이름>`이다.
- 폴더가 없으면 만든다.

## 2. 내려받기
저장소 zip 주소: `https://github.com/dessa95/vibe_coding_teacher/archive/refs/heads/main.zip`
압축을 풀면 `vibe_coding_teacher-main/` 폴더가 나온다. 스킬은 그 안의 `plugins/vibe-coding/skills/vibe-coding-app/` 폴더다.

Windows (PowerShell):
```powershell
$tmp = Join-Path $env:TEMP "vibe_skill"
Remove-Item $tmp -Recurse -Force -ErrorAction SilentlyContinue
New-Item -ItemType Directory -Path $tmp | Out-Null
Invoke-WebRequest "https://github.com/dessa95/vibe_coding_teacher/archive/refs/heads/main.zip" -OutFile "$tmp\main.zip"
Expand-Archive "$tmp\main.zip" -DestinationPath $tmp -Force
$src = "$tmp\vibe_coding_teacher-main\plugins\vibe-coding\skills\vibe-coding-app"
```

Mac / Linux:
```bash
tmp="$(mktemp -d)"
curl -L -o "$tmp/main.zip" "https://github.com/dessa95/vibe_coding_teacher/archive/refs/heads/main.zip"
unzip -q "$tmp/main.zip" -d "$tmp"
src="$tmp/vibe_coding_teacher-main/plugins/vibe-coding/skills/vibe-coding-app"
```

인터넷이 막혀 있으면 선생님에게 "저장소 페이지에서 Code → Download ZIP을 눌러 내려받은 뒤, 파일이 어디 있는지 알려 주세요"라고 하고, 그 zip으로 이어서 진행한다.

## 3. 스킬 복사
1단계에서 정한 위치에 `vibe-coding-app` 폴더를 통째로 복사한다.
- 이미 있으면 **최신 버전으로 덮어쓴다** (업데이트).
- 복사 뒤 `SKILL.md`와 `references/` 폴더가 있는지 확인한다.

## 4. 작업 폴더 만들기
앱을 만들 폴더를 바탕화면에 만든다.
- 이름: `AI앱개발` (선생님이 다른 이름을 원하면 그 이름)
- 바탕화면 위치는 컴퓨터마다 다르다(OneDrive 바탕화면일 수 있음). Windows는 `[Environment]::GetFolderPath('Desktop')`로 실제 위치를 찾는다. Mac은 `~/Desktop`.
- 그 안에 `my-context.md`의 템플릿을 두지 않는다(개인 설정 파일은 1단계 위치에 둔다).
- 앞으로 **앱 하나 = 폴더 하나**로 이 안에 만든다는 것을 선생님에게 알려 준다.

## 5. 개인 설정 파일 만들기 (선생님에게 질문)
`references/my-context.template.md`를 바탕으로 질문을 **한 번에 하나씩, 최대 5개만** 한다. 모르거나 건너뛰고 싶다고 하면 비워 둔다.
1. 학교 이름과 담당(과목·학년·업무)은?
2. 앱에 제작자로 이름을 표시할까요? (표시할 이름, 또는 표시 안 함)
3. 앱 관리자 로그인에 쓸 아이디는? (**비밀번호는 묻지 않는다.** 비밀번호는 앱마다 스크립트 속성에 직접 넣는다고 알려 준다)
4. 앱을 주로 확인할 기기는? (예: 학교 PC, 아이패드, 갤럭시)
5. 시정표를 앱에 쓸 일이 있으면 알려 주세요 (없으면 건너뛰기)

컴퓨터 정보(운영체제, 파이썬 명령, 작업 폴더 경로)는 묻지 말고 네가 확인해서 채운다.
답을 템플릿 형식에 맞춰 1단계의 개인 설정 파일 위치에 저장한다. 이미 파일이 있으면 덮어쓰지 말고 "기존 설정을 그대로 둘까요, 새로 만들까요?"라고 묻는다.

## 6. 정리와 확인
- 임시로 내려받은 zip과 압축 푼 폴더를 지운다.
- 설치된 위치에 `SKILL.md`가 있는지 다시 확인한다.

## 7. 선생님에게 마무리 안내 (이 내용을 쉬운 말로 전한다)
1. **도구를 한 번 껐다가 다시 켜 주세요.** 그래야 스킬이 적용됩니다.
2. **다음부터는 작업 폴더에서 시작하세요.** 지금 쓰는 도구에 맞는 방법만 알려 준다.
   - Claude Code 데스크톱 앱: 새 대화에서 폴더 선택 → 바탕화면 `AI앱개발` 선택
   - 터미널에서 쓰는 도구(Claude Code, Codex, Gemini CLI): 파일 탐색기에서 `AI앱개발` 폴더를 연다 → 빈 곳에서 오른쪽 클릭 → "터미널에서 열기" → `claude` / `codex` / `gemini` 입력 (지금 쓰는 도구 이름 하나만 알려 준다)
3. **이렇게 말해 보세요**:
   - "AI앱개발 폴더 안에 '자리배치' 폴더 만들고, 우리 반 자리 배치 앱 계획부터 세워 줘."
   - 이어서 할 때: "자리배치 폴더의 HANDOFF 읽고 이어서 개발해 줘."
4. 처음 배포할 때 구글 계정 로그인(clasp login)과 Apps Script API 켜기는 선생님이 직접 해야 하며, 그때 클릭 순서대로 안내하겠다고 알려 준다.

## 업데이트·삭제
- **업데이트**: 선생님이 "바이브 코딩 스킬 업데이트해 줘"라고 하면 2~3단계만 다시 한다. 개인 설정 파일은 건드리지 않는다.
- **삭제**: 1단계 위치의 `vibe-coding-app` 폴더를 지운다. 개인 설정 파일과 작업 폴더는 선생님에게 물어본 뒤에만 지운다.
