# 비밀값과 로그인

## 원칙
1. **새 앱**: 비밀번호, API 키, 시트 ID는 코드에 쓰지 않고 **스크립트 속성**에서 읽는다.
2. **기존 앱**: 지금 쓰는 로그인 방식(코드 안 비밀번호, 해시 등)은 **선생님이 요청할 때만** 바꾼다. 마음대로 고치면 로그인이 막힐 수 있다.
3. README, HANDOFF.md, 테스트 파일, 빌드 결과물에도 실제 값을 쓰지 않는다. 대신 "비밀번호는 스크립트 속성 `ADMIN_PW`에 있음"처럼 **위치만** 적는다.
4. 선생님에게 비밀번호나 키를 **대화창에 쓰라고 하지 않는다.** "스크립트 속성에 넣으셨으면 '넣었어'라고 말씀해 주세요"처럼 이름만 주고받는다.
5. 키는 **각 선생님이 자기 계정으로 직접 발급**한다(Gemini, NEIS, Firebase).

## 스크립트 속성에 넣는 방법 (선생님 안내용)
1. https://script.google.com 접속 → 해당 프로젝트 열기
2. 왼쪽 톱니바퀴 **⚙ 프로젝트 설정**
3. 맨 아래 **스크립트 속성 → 스크립트 속성 추가**
4. 속성 이름과 값을 넣고 **저장**
   - `ADMIN_ID`: 관리자 아이디
   - `ADMIN_PW`: 관리자 비밀번호
   - `GEMINI_API_KEY`: Gemini 키 (AI 기능이 있을 때)
   - `NEIS_API_KEY`: 나이스 인증키 (급식·학사일정이 있을 때)
- `clasp push`를 해도 스크립트 속성은 지워지지 않는다.
- 속성을 넣기 **전에** 배포하면 로그인이 막히므로, 처음에는 속성부터 넣게 안내한다.

## 코드에서 읽기
```js
function getSecret_(name) {
  var v = PropertiesService.getScriptProperties().getProperty(name);
  if (!v) throw new Error('스크립트 속성 "' + name + '"이(가) 없습니다. 프로젝트 설정에서 추가해 주세요.');
  return v;
}
```

## 한/영 전환 실수도 통과시키기
선생님들은 한글 자판 상태로 비밀번호를 치는 일이 잦다. 비밀번호를 두 개 저장하지 말고, **입력값을 영문 자판 기준으로 바꿔서** 비교한다. (아래 함수는 겹받침·겹모음·쌍자음까지 테스트했다.)

```js
// 한글 자판으로 친 글자를 같은 자리의 영문 자판 글자로 바꾼다.
// 예: 'ㅁㅠㅊ' → 'abc', '가나다' → 'rkskek', 'abc123!' → 'abc123!' (영문은 그대로)
function toQwerty(input) {
  var CHO = ['r','R','s','e','E','f','a','q','Q','t','T','d','w','W','c','z','x','v','g'];
  var JUNG = ['k','o','i','O','j','p','u','P','h','hk','ho','hl','y','n','nj','np','nl','b','m','ml','l'];
  var JONG = ['','r','R','rt','s','sw','sg','e','f','fr','fa','fq','ft','fx','fv','fg','a','q','qt','t','T','d','w','c','z','x','v','g'];
  var JAMO = {'ㄱ':'r','ㄲ':'R','ㄳ':'rt','ㄴ':'s','ㄵ':'sw','ㄶ':'sg','ㄷ':'e','ㄸ':'E','ㄹ':'f','ㄺ':'fr','ㄻ':'fa','ㄼ':'fq','ㄽ':'ft','ㄾ':'fx','ㄿ':'fv','ㅀ':'fg','ㅁ':'a','ㅂ':'q','ㅃ':'Q','ㅄ':'qt','ㅅ':'t','ㅆ':'T','ㅇ':'d','ㅈ':'w','ㅉ':'W','ㅊ':'c','ㅋ':'z','ㅌ':'x','ㅍ':'v','ㅎ':'g',
    'ㅏ':'k','ㅐ':'o','ㅑ':'i','ㅒ':'O','ㅓ':'j','ㅔ':'p','ㅕ':'u','ㅖ':'P','ㅗ':'h','ㅘ':'hk','ㅙ':'ho','ㅚ':'hl','ㅛ':'y','ㅜ':'n','ㅝ':'nj','ㅞ':'np','ㅟ':'nl','ㅠ':'b','ㅡ':'m','ㅢ':'ml','ㅣ':'l'};
  var out = '';
  for (var i = 0; i < input.length; i++) {
    var ch = input[i], code = ch.charCodeAt(0);
    if (code >= 0xAC00 && code <= 0xD7A3) {
      var n = code - 0xAC00;
      out += CHO[Math.floor(n / 588)] + JUNG[Math.floor((n % 588) / 28)] + JONG[n % 28];
    } else if (JAMO[ch]) out += JAMO[ch];
    else out += ch;
  }
  return out;
}

function checkAdmin(id, pw) {
  var okId = String(id).trim() === getSecret_('ADMIN_ID');
  var okPw = toQwerty(String(pw)) === toQwerty(getSecret_('ADMIN_PW'));
  return okId && okPw;
}
```
- 비교는 반드시 **서버(Code.gs)**에서 한다. 화면 JS에 비밀번호를 내려보내지 않는다.

## 키 발급 안내 (선생님 각자)
- **Gemini API 키**: https://aistudio.google.com → 왼쪽 "Get API key" → "Create API key" → 복사해서 스크립트 속성 `GEMINI_API_KEY`에 넣기. 무료 등급 한도는 바뀔 수 있으니 시작할 때 최신 한도를 확인해서 알린다. 503이나 한도 초과에 대비해 재시도하고 다른 모델로 넘어가게 만든다.
- **NEIS 교육정보 인증키**: https://open.neis.go.kr 로그인 → 마이페이지 → 인증키 신청 → 스크립트 속성 `NEIS_API_KEY`
- **Firebase**: `firebase-realtime.md` 참고. 웹용 apiKey는 원래 공개되는 값이고, 진짜 잠금장치는 **보안 규칙**이다.

## 키가 새었을 때 바꾸는 순서
**새로 발급 → 앱에 새 값 넣기 → 잘 되는지 확인 → 옛 값 삭제.** 옛 값을 먼저 지우면 앱이 멈춘다.

## 학생 로그인
- 기본: 학번 + 이름 + 교사가 나눠 준 개인 코드 → 처음 로그인 뒤 학생이 자기 비밀번호를 정함
- 학생 비밀번호는 원문이 아니라 해시(SHA-256 + 솔트)로 저장한다: `Utilities.computeDigest(Utilities.DigestAlgorithm.SHA_256, salt + pw)`
- 학번·이름 칸을 암호화한 앱(`student-privacy.md`)에서는 학번으로 학생을 찾을 때 `학번찾기` 열의 `Pii.index(학번)` 값끼리 비교한다. 로그인 뒤에는 학생ID로만 다룬다.
- 선생님이 나중에 다시 봐야 하는 개인 코드·PIN은 해시 대신 `Pii.lock`으로 암호화한다(해시는 되돌릴 수 없다).

## 외부 사이트 자동 로그인
- 업무 포털이나 나이스 같은 사이트 자동 로그인은 보안 위험이 있다. 네트워크, IP, 사이트 변경 때문에 **될 때도 안 될 때도** 있다. 만들기 전에 이 점을 쉬운 말로 알리고, 본인 PC 전용으로만 만든다.
- 다른 선생님께 줄 배포본에는 넣지 않는다.
