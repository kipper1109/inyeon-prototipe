# 이음 IEUM · 인연을 잇다 — 프로토타입

인연(연락·추억·모임)을 이어 가는 개인 공간 서비스의 **공개 테스트용 시제품**을 GitHub Pages로 올린 것입니다.

- 주소: https://kipper1109.github.io/inyeon-prototipe/
- 파일: `index.html` 한 장으로 동작하는 정적 웹 앱

## 꼭 알아 두세요

- **공개 웹사이트입니다.** 누구나 주소만 알면 열 수 있습니다.
- **계정은 Firebase Authentication(이메일 + 비밀번호)으로 만들고 로그인합니다.** 같은 이메일로 로그인하면 PC·휴대폰 등 다른 기기에서도 같은 프로필·친구·채팅·추억·일상 보드를 이어서 쓸 수 있습니다. (Firebase 프로젝트 `ieum-prototype`, 무료 Spark 요금제)
  - 비밀번호는 **이 앱이 어디에도 저장하지 않습니다**(`localStorage`·Firestore 모두 X). 비밀번호는 Firebase Authentication이 암호화해 보관하며, 로그인 세션은 Firebase Auth가 유지합니다.
  - 비밀번호를 잊으면 로그인 화면의 **`비밀번호를 잊으셨나요?`** 에서 가입한 이메일로 재설정 메일을 받을 수 있습니다.
  - 예전 버전에서 이 브라우저에만 만들던 로컬 계정(평문 비밀번호 저장)은 더 이상 쓰지 않습니다. 남아 있던 로컬 계정 정보는 첫 실행 때 지워지며, 안내에 따라 이메일 계정으로 새로 가입하면 됩니다.
- 프로필·친구 관계·채팅·추억/일상 보드·가벼운 설정은 **Firebase Cloud Firestore**(무료 Spark 플랜, 서울 `asia-northeast3`)에 저장되어 **계정을 따라 기기 사이에 실시간으로 동기화**됩니다.
  - `ieum_users/{userId}` — 공개 프로필 (`id`, `displayName`, `emoji`, `updatedAt`)
  - `ieum_friendships/{pairId}` — 상호 친구 관계와 양쪽 프로필 + 친구별 보드 설정 (`boardShared`: 둘이 함께 꾸미기 true/false(기본 true), `boardTheme`: 둘이 함께 보는 보드 스타일 `tree`·`gallery`)
  - `ieum_friendships/{pairId}/board/{itemId}` — **친구별 공유 보드**에 둘이 함께 단 사진·편지·글귀 (`title`, `date`, `text`, `kind`(photo|letter|quote), `quote`(0~7), `with`, `user`, `authorUid`, `authorName`, `emoji`, `tint`, `photoData`, `updatedAt`). `boardShared === true`인 친구 보드에서 실시간(`onSnapshot`)으로 함께 꾸밉니다.
  - `ieum_chats/{pairId}/messages/{messageId}` — 채팅 메시지 (`from`, `to`, `text`, `date`, `ts`)
  - `ieum_memories/{userId}/items/{memoryId}` — 추억/일상 보드 기록 (`title`, `date`, `text`, `kind`(photo|letter|quote), `quote`, `with`, `user`, `emoji`, `tint`, `photoData`, `updatedAt`). 나만의 보드 또는 `🔒 나만 보기/수정`인 친구 보드의 기록이 여기에 저장됩니다. 사진은 최대 640px·JPEG로 줄여 저장하며(보통 약 15~60KB), 문서가 700KB를 넘으면 사진을 빼고 엽서로 저장합니다.
  - `ieum_settings/{userId}` — 가벼운 설정 (`dailyTheme`: tree|gallery, `dailyFilter`, `boardThemes`: `{ [friendId|'self']: 'tree' | 'gallery' }` — 친구마다 따로 저장되는 보드 스타일, 선택 필드 `boardShared`, `contactPrefs`: `{ [friendId]: { last, cycle, notes, interest, lifeStage, militaryRank, lifeStageAt } }` — 친구별 마지막 연락일·연락 주기·메모·관심사에 더해, 친구의 생애·시기 태그(군인·대학생·취준생·직장인·신혼/육아·해외거주·자영업, 군 계급, 태그 시점)를 기기 사이에 동기화, `updatedAt`)
- **Firestore 보안 규칙**은 로그인한 사용자(`request.auth`) 기준으로 잠겨 있습니다.
  - `ieum_users`: 읽기 = 로그인한 사용자, 쓰기 = 본인(`request.auth.uid == userId`)만
  - `ieum_friendships`, `ieum_friendships/{pairId}/board/{itemId}`, `ieum_chats`: 로그인한 사용자만 읽기·쓰기
  - `ieum_memories/{userId}/items`, `ieum_settings/{userId}`: 본인만 읽기·쓰기
  - 그 외 모든 경로: 차단 (`allow read, write: if false;`)
  - 로그인하지 않은(비인증) 외부 접근은 403으로 차단됩니다.
- **🐾 강아지 산책 수다 (Puppy Check-in · 3턴 기록 + 생애·시기 추론)**: 매일 일기를 강요하지 않고, **가벼운 트리거가 있을 때만** 홈(`오늘`)에 살짝 나타나는 강아지 체크인 카드로 그날 만난 인연을 기록합니다.
  - **트리거**: ① 위치 체크인 시뮬레이션(카드/런처의 `📍 위치 알림 시뮬레이션` 또는 `⚙ 테스트 패널`, 잠실·강남·송파 프리셋 + 브라우저 Geolocation 권한으로 동네 찾기) ② 주말(금·토·일, 3일 쿨다운) ③ 연락 주기 도래 인연이 있을 때(7일 쿨다운). `오늘은 패스`로 언제든 닫을 수 있고, 하루 한 번 저장하면 그날은 다시 묻지 않습니다.
  - **3턴 강아지 대화**: ① 누구랑·어떤 자리(연락처 칩 / 나 혼자 / ＋새 인연 + 상황 칩) ② 어디서·뭐 했어요(동네별 장소 칩 + 메뉴 칩, 잠실+감자탕이면 `오 혹시 주은감자탕 갔나요?`) ③ 친구 요즘 상태 태그(군인+계급·대학생·취준생·직장인·신혼/육아·해외거주·자영업·넘어가기). 각 단계는 칩 탭 또는 **한 줄 자유 입력**(예: `잠실서 휴가 나온 민수랑 감자탕 먹었어`)으로도 됩니다(외부 유료 LLM 없이 규칙 기반 한국어 파서).
  - **저장**: `저장할 기억 카드: 언제 · 누구 · 어디 · 메뉴·활동 · 상황 · 친구 상태` 미리보기 후 저장 → 기존 `ieum_memories/{userId}/items`에 구조화 필드(`checkin`, `location`, `place`, `menu`, `occasion`, `lifeStage`, `militaryRank`, `friendName`)와 함께 기록되고, 친구의 마지막 연락·만남 날짜와 `lifeStage`가 `ieum_settings/{userId}.contactPrefs`로 동기화됩니다(보안 규칙 변경 없음).
  - **생애·시기 추론 편지**: 친구에게 `lifeStage`가 있으면 채팅 하단 `#ieumTopicBar`와 홈 주기 편지가 이번 달 + 지난 만남을 합쳐 시기 맞춤 주제를 제안합니다(예: 군인·병장 12월 → "이제 병장쯤 됐겠어요. 지난번 휴가 나와서 잠실 주은감자탕… 보통 이맘때가 혹한기 훈련 시즌인데, '혹한기 때 무슨 일 있었어?'"). 우선순위는 기념일·생일 > 추억 회상 > 생애·시기 추론 > 명절·시즌 > 일반 안부.
  - **투명성**: 백그라운드 GPS 지오펜싱은 네이티브 앱 래퍼가 필요하며, 웹 프로토타입에서는 위치 시뮬레이션 프리셋·브라우저 위치 권한(선택)·주말/주기 트리거로 동작합니다. 문장 구조화도 결정적 규칙 기반 파서입니다.
- **일상 탭 — 친구별 인연 꾸미기 보드**: 인물 선택 칩(친구별 + `🤍 나만의 보드`)으로 친구마다 독립된 **`OO와의 트리` / `OO와의 갤러리`**를 오갑니다. 친구마다 스타일(트리·갤러리)이 따로 저장됩니다.
  - **`🤝 둘이 함께 꾸미기` / `🔒 나만 보기/수정` 토글**(친구 보드): 함께 꾸미기를 켜면 단 기록이 `ieum_friendships/{pairId}/board`에 저장되어 상대의 같은 보드에 새로고침 없이 바로 나타나고(작성자 표시), 끄면 나만 보는 개인 보드(`ieum_memories`)가 됩니다.
  - **`🏷️ 글귀 하나 달기`**: 직접 쓰지 않고 탭 한 번으로 다는 따뜻한 글귀 카드 8종(오늘 문득 생각났어 / 고마워, 늘 응원해 / 조만간 맛있는 거 먹자 / 오늘도 수고했어 / 덕분에 웃었어 / 쉬엄쉬엄 해 / 네 생각나서 들렀어 / 함께여서 좋았어). 트리에서는 리본 태그 오너먼트로, 갤러리에서는 미니 액자 속 캘리그라피 엽서로 전시됩니다.
- 웹 `firebaseConfig`의 `apiKey`는 클라이언트 공개 식별자입니다. Admin SDK·서비스 계정 키는 사용하지 않습니다.
- 친구 초대 링크(`?invite=...`)나 초대 코드를 친구가 수락하면, 로그인한 양쪽 계정의 이음에 친구와 대화방이 **자동으로(새로고침 없이)** 추가되고 채팅이 실시간으로 오갑니다.
- 시제품이라 민감한 개인정보는 넣지 마세요. 결제·구독은 모의 동작입니다.

## 파일

| 파일 | 내용 |
| --- | --- |
| `index.html` | 프로토타입 본체 (Firebase Auth 로그인 + Firestore 실시간 동기화 포함) |
| `.nojekyll` | GitHub Pages에서 Jekyll 처리 없이 정적 파일을 그대로 배포 |
