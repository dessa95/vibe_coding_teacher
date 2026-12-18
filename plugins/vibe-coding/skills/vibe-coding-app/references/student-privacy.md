# 학생 개인정보는 UID로

학생 이름·학번이 들어가는 앱(출석, 과제 확인, 상담 기록, 퀴즈 결과, 자리 배치 등)은 **첫 버전부터** 이렇게 만든다.
**화면은 지금처럼 이름이 보이고, 시트 파일에서만 가려진다.** 선생님이 쓰는 방식은 하나도 바뀌지 않는다.

선생님께는 한 줄로 설명한다: "시트 파일이 잘못 공유되거나 캡처되어도 누가 누구인지 알 수 없게 만들어요."

## 1. 시트 구조: 학생은 무작위 번호표(UID)로 잇는다

| 탭 | 열 예시 | 원칙 |
|---|---|---|
| `학생` | 학생ID · 반 · 번호 · 상태 · **이름 · 학번 · 연락처 · 생일 · 메모** · 학번찾기 | 이름·학번·연락처는 **이 탭 한 곳에만**. 굵은 칸은 암호화 |
| `출결`, `점수`, `제출`, `응답`, `상담` … | 날짜 · **학생ID** · 내용 | 이름·학번을 **적지 않는다**. 학생ID만 |

- 학생ID는 `newStudentUid()`로 만든 **무작위 값**(`s_3f9a1c27b84e5d60` 같은 모양)이다. 번호·학번·이름으로 만들지 않는다(짐작할 수 있다). 한 번 붙이면 바꾸지 않는다.
- 화면에 이름이 필요하면 **서버(Code.gs)에서** 학생 탭을 읽어 학생ID로 이어 붙인 뒤 보낸다.
- 학생 화면에는 **그 학생 자신의 정보만** 보낸다. 다른 학생의 이름·점수를 화면 JS로 내려보내지 않는다.
- Firebase(실시간)를 쓰면 이름 대신 학생ID나 "새 글 있음" 같은 신호만 둔다.

## 2. 무엇을 잠그고 무엇을 그대로 두나

| 잠근다 (암호화) | 그대로 둔다 |
|---|---|
| 이름, 학번, 연락처, 보호자 정보, 생일, 이메일, 메모 | 학생ID, 반, 번호, 상태, 날짜, 만든 시각 |
| 상담 내용, 건강·가정 관련 글, 사유, 학생이 쓴 답 | 찾고 거르고 정렬하는 데 쓰는 칸 |
| 학생 개인 코드·PIN(선생님이 다시 봐야 하면 해시 대신 암호화) | 학생 비밀번호(다시 볼 필요 없으면 **해시**가 더 낫다: `secrets-and-login.md`) |

학번이나 이름으로 학생을 **찾아야** 하면(학생 로그인 등) 잠근 칸 옆에 `Pii.index(학번)` 값을 `학번찾기` 열에 함께 저장하고, 그 열끼리 비교한다. 같은 학번은 늘 같은 값이 되지만 열쇠 없이는 원래 학번을 알 수 없다. 학생이 수백 명 이하이면 학생 탭을 한 번 읽어 모두 풀어서 찾아도 충분히 빠르다.

## 3. 코드 (Code.gs 아래에 그대로 붙여 넣기)

- 열쇠는 스크립트 속성 `DATA_KEY`. **처음 잠글 때 저절로 만들어진다.** 코드·시트·README·HANDOFF.md에 값을 적지 않는다.
- 잠근 값은 `enc1:`로 시작한다. 같은 글자라도 칸마다 다른 값이 된다.
- `where`(예: `'학생|이름|' + 학생ID`)를 함께 서명하므로, 시트에서 암호문을 다른 학생 칸으로 옮겨 붙이면 풀리지 않는다(바꿔치기 방지).
- `unlock`은 `enc1:`이 아닌 값은 그대로 돌려준다. 예전 평문 데이터가 섞여 있어도 읽힌다.
- Node에서 Apps Script 흉내 환경으로 시험함: 한글·이모지·긴 글(6KB) 왕복, 다른 칸·변조·다른 열쇠 거부, 빈 칸, 찾기 표식.

```js
/**
 * 학생 개인정보 칸 잠그기 — Code.gs 아래에 그대로 붙여 넣는다.
 * - 열쇠: 스크립트 속성 DATA_KEY. 처음 잠글 때 저절로 만들어지고, 이 값이 곧 '복구 열쇠'다.
 * - 저장 형태: "enc1:..." 같은 값이 같아도 칸마다 다른 암호문이 된다.
 * - where('학생|이름|UID')를 함께 서명하므로, 암호문을 다른 학생 칸으로 옮겨 붙이면 풀리지 않는다.
 */
var Pii = {
  PREFIX: 'enc1:',
  _k: null,

  keys_: function () {
    if (Pii._k) return Pii._k;
    var props = PropertiesService.getScriptProperties();
    var s = props.getProperty('DATA_KEY');
    if (!s) {
      s = Utilities.base64EncodeWebSafe(Utilities.computeDigest(Utilities.DigestAlgorithm.SHA_256, Utilities.getUuid() + Utilities.getUuid() + Utilities.getUuid()));
      props.setProperty('DATA_KEY', s);
    }
    var master = Utilities.base64DecodeWebSafe(s);
    Pii._k = {
      enc: Utilities.computeHmacSha256Signature(Utilities.newBlob('enc').getBytes(), master),
      mac: Utilities.computeHmacSha256Signature(Utilities.newBlob('mac').getBytes(), master),
    };
    return Pii._k;
  },

  /** 글자 → 암호문. 빈 칸은 빈 칸 그대로 */
  lock: function (text, where) {
    if (text === '' || text === null || text === undefined) return '';
    var k = Pii.keys_();
    var nonce = Utilities.computeDigest(Utilities.DigestAlgorithm.SHA_256, Utilities.getUuid()).slice(0, 16);
    var body = Pii.xor_(k.enc, nonce, Utilities.newBlob(String(text)).getBytes());
    var data = nonce.concat(body);
    return Pii.PREFIX + Utilities.base64EncodeWebSafe(data.concat(Pii.tag_(k.mac, where, data)));
  },

  /** 암호문 → 글자. 암호문이 아니면 그대로 돌려준다(예전에 넣은 평문도 읽힘) */
  unlock: function (value, where) {
    value = value === null || value === undefined ? '' : String(value);
    if (value.indexOf(Pii.PREFIX) !== 0) return value;
    var k = Pii.keys_();
    var all = Utilities.base64DecodeWebSafe(value.slice(Pii.PREFIX.length));
    if (all.length < 32) throw new Error('학생 정보를 풀 수 없어요: ' + where);
    var data = all.slice(0, all.length - 16);
    var want = Pii.tag_(k.mac, where, data);
    var got = all.slice(all.length - 16);
    var diff = 0;
    for (var i = 0; i < 16; i++) diff |= want[i] ^ got[i];
    if (diff) throw new Error('학생 정보를 풀 수 없어요(열쇠가 바뀌었거나 시트에서 암호문을 고침): ' + where);
    return Utilities.newBlob(Pii.xor_(k.enc, data.slice(0, 16), data.slice(16))).getDataAsString('UTF-8');
  },

  /** 찾기용 표식: 같은 글자는 늘 같은 값(학번으로 학생 찾기 등). 열쇠 없이는 원래 글자를 알 수 없다 */
  index: function (text) {
    var t = String(text === null || text === undefined ? '' : text).trim();
    if (!t) return '';
    var sig = Utilities.computeHmacSha256Signature(Utilities.newBlob('idx|' + t).getBytes(), Pii.keys_().mac);
    return 'idx1:' + Utilities.base64EncodeWebSafe(sig.slice(0, 12));
  },

  xor_: function (key, nonce, bytes) {
    var out = [];
    for (var b = 0; b * 32 < bytes.length; b++) {
      var ks = Utilities.computeHmacSha256Signature(nonce.concat([0, 0, (b >> 7) & 127, b & 127]), key);
      for (var j = 0; j < 32 && b * 32 + j < bytes.length; j++) {
        out.push((((bytes[b * 32 + j] ^ ks[j]) & 255) << 24) >> 24);
      }
    }
    return out;
  },

  tag_: function (key, where, data) {
    var w = Utilities.newBlob(String(where)).getBytes();
    return Utilities.computeHmacSha256Signature([w.length & 127, (w.length >> 7) & 127].concat(w, data), key).slice(0, 16);
  },
};

/** 새 학생 UID: 무작위라서 번호·이름을 짐작할 수 없다 */
function newStudentUid() {
  return 's_' + Utilities.getUuid().replace(/-/g, '').slice(0, 16);
}
```

### 쓰는 법

```js
// 저장할 때
// 학생 탭 열 순서: 학생ID | 반 | 번호 | 상태 | 이름 | 학번 | 연락처 | 학번찾기
function saveStudent_(s) {          // s = { id(고칠 때만), ban, no, name, studentNo, phone }
  var sh = SpreadsheetApp.getActive().getSheetByName('학생');
  var id = s.id || newStudentUid();
  var w = function (col) { return '학생|' + col + '|' + id; };
  var row = [id, s.ban, s.no, s.status || '재학',
             Pii.lock(s.name, w('이름')),
             Pii.lock(s.studentNo, w('학번')),
             Pii.lock(s.phone, w('연락처')),
             Pii.index(s.studentNo)];          // 학번찾기
  var ids = sh.getRange(1, 1, Math.max(sh.getLastRow(), 1), 1).getValues()
    .map(function (r) { return r[0]; });
  var at = ids.indexOf(id);
  if (at > 0) sh.getRange(at + 1, 1, 1, row.length).setValues([row]);   // 고치기
  else sh.appendRow(row);                                                 // 새 학생
  return id;
}

// 읽을 때
function readStudents_() {
  var rows = SpreadsheetApp.getActive().getSheetByName('학생').getDataRange().getValues().slice(1);
  return rows.map(function (r) {
    var id = r[0];
    var w = function (col) { return '학생|' + col + '|' + id; };
    return { id: id, ban: r[1], no: r[2], status: r[3],
             name: Pii.unlock(r[4], w('이름')),
             studentNo: Pii.unlock(r[5], w('학번')),
             phone: Pii.unlock(r[6], w('연락처')) };
  });
}

// 학번으로 찾기 (학생 로그인 등)
function findByStudentNo_(no) {
  var key = Pii.index(no);
  var rows = SpreadsheetApp.getActive().getSheetByName('학생').getDataRange().getValues();
  for (var i = 1; i < rows.length; i++) if (rows[i][7] === key) return rows[i][0];  // 학생ID
  return null;
}
```

- `where`에는 **바뀌지 않는 값**(탭 이름·열 이름·학생ID)만 쓴다. 행 번호를 쓰면 정렬·삭제 뒤 풀리지 않는다.
- 잠근 칸은 시트에서 직접 고치지 않는다(풀리지 않게 된다). 고칠 일은 앱 화면에서 한다. 선생님께도 이렇게 알린다.
- 칸 하나에는 5만 자까지 들어간다. 잠그면 길이가 약 1.4배가 되므로 긴 글은 미리 확인한다.

## 4. 복구 열쇠 (가장 중요)

암호화를 켠 직후 선생님께 클릭 순서대로 안내한다:
1. Apps Script 편집기 → 왼쪽 ⚙ **프로젝트 설정**
2. 맨 아래 **스크립트 속성**에서 `DATA_KEY`의 값을 복사
3. 메모장에 붙여 USB에 저장하거나 인쇄해서 **구글 계정 밖에** 보관

- "이 값을 잃으면 **아무도(만든 사람도) 학생 정보를 풀 수 없어요**"라고 분명히 말한다.
- 에이전트는 이 값을 대화창·파일에 옮겨 적지 않는다. 선생님께 붙여 달라고 하지도 않는다.
- 앱에 설정 화면이 있다면 "복구 열쇠 보기"(비밀번호 다시 확인 → 열쇠 표시 → "보관했어요" 체크) 버튼을 두면 좋다.
- 스크립트를 새로 만들거나 옮기면 `DATA_KEY`에 보관한 값을 다시 넣어야 예전 데이터가 풀린다.

## 5. 이미 실제 이름이 든 앱을 바꿀 때

그 자리에서 칸을 바꾸지 않는다. **구글 시트의 '버전 기록'에 옛 평문이 그대로 남기 때문이다.**

1. 선생님께 계획을 먼저 말하고 허락을 받는다(시트를 바꾸는 큰 작업).
2. 새 스프레드시트를 만들고, 탭마다 학생ID를 붙이고 이름·학번 칸을 잠가서 옮긴다. 선생님이 직접 만든 다른 탭도 그대로 복사한다.
3. **옮긴 뒤 대조한다**: 새 시트를 풀어서 읽은 결과가 옛 시트와 한 칸도 다르지 않은지 탭마다 비교한다. 다르면 새 시트를 버리고 멈춘다.
4. 같으면 앱이 새 시트를 보게 바꾼다(시트 ID를 스크립트 속성에 둔 경우 그 값만 바꾼다). 옛 시트는 지우지 말고 이름 끝에 "(암호화 전 · 확인 후 정리)"를 붙여 둔다.
5. 선생님이 며칠 써 보고 괜찮다고 하면, **옛 시트와 옛 백업 파일**을 선생님이 직접 휴지통으로 보낸다(지우기는 선생님 허락 뒤에만).

## 6. 암호화해도 평문이 남는 곳 (선생님께 알려 둘 것)

- 엑셀·CSV로 **내려받은 파일**, 인쇄물, 화면 캡처
- 앱이 만든 **JSON 백업**이나 다른 시트로 내보낸 사본(백업도 잠근 채로 두는 것이 좋다)
- 브라우저가 기억해 둔 화면 데이터, `CacheService`에 잠시 넣어 둔 값
- 이런 것은 "필요할 때만 만들고, 쓴 뒤 지우기"로 안내한다.

## 7. 점검표

- [ ] 기록 탭에 이름·학번 열이 없다(학생ID만 있다)
- [ ] 학생 탭을 시트에서 열면 이름·학번·연락처가 `enc1:…`로 보인다
- [ ] 앱 화면에서는 이름이 정상으로 보이고, 고치기·지우기 뒤에도 다른 학생 이름이 섞이지 않는다
- [ ] 학생 화면 소스(개발자 도구)에 다른 학생 정보가 없다
- [ ] `DATA_KEY`가 코드·README·HANDOFF.md에 없다. HANDOFF.md에는 "열쇠는 스크립트 속성 DATA_KEY, 선생님이 따로 보관"처럼 **위치만** 적었다
- [ ] 선생님이 복구 열쇠를 보관했다고 답했다
- [ ] 시험은 가짜 이름(김예시1 등)으로 했다
