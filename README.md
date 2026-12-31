# 이음 IEUM · 인연을 잇다 — 프로토타입

인연(연락·추억·모임)을 이어 가는 개인 공간 서비스의 **공개 테스트용 시제품**을 GitHub Pages로 올린 것입니다.

- 주소: https://kipper1109.github.io/inyeon-prototipe/
- 파일: `index.html` 한 장으로 동작하는 정적 웹 앱

## 꼭 알아 두세요

- **공개 웹사이트입니다.** 누구나 주소만 알면 열 수 있습니다.
- 프로필(이름·이모지)·친구 관계·채팅 메시지는 **Firebase Cloud Firestore**(무료 Spark 플랜, 서울 `asia-northeast3`)에 저장되어 **기기 사이에 실시간으로 동기화**됩니다.
  - `ieum_users/{userId}` — 공개 프로필 (`id`, `displayName`, `emoji`, `updatedAt`)
  - `ieum_friendships/{pairId}` — 상호 친구 관계와 양쪽 프로필
  - `ieum_chats/{pairId}/messages/{messageId}` — 채팅 메시지 (`from`, `to`, `text`, `date`, `ts`)
- **비밀번호는 Firestore로 보내지 않습니다.** 가입 정보(비밀번호 포함)는 지금처럼 **이 브라우저(`localStorage`)에만** 암호화 없이 남습니다. 실제로 쓰는 비밀번호·실제 개인정보는 넣지 마세요.
- 시제품이라 Firestore 보안 규칙은 위 `ieum_` 컬렉션 3개에 한해 읽기·쓰기를 열어 둔 상태입니다(로그인 인증 없음). 누구나 읽고 쓸 수 있으니 민감한 내용은 넣지 마세요.
- 웹 `firebaseConfig`의 `apiKey`는 클라이언트 공개 식별자입니다. Admin SDK·서비스 계정 키는 사용하지 않습니다.
- 친구 초대 링크(`?invite=...`)나 초대 코드를 친구가 수락하면, 양쪽 기기의 이음에 친구와 대화방이 **자동으로(새로고침 없이)** 추가되고 채팅이 실시간으로 오갑니다.
- 실제 서비스로 쓰려면 계정 인증(Firebase Auth 등)과 사용자별 보안 규칙이 필요합니다.

## 파일

| 파일 | 내용 |
| --- | --- |
| `index.html` | 프로토타입 본체 (Firebase Firestore 실시간 동기화 포함) |
| `.nojekyll` | GitHub Pages에서 Jekyll 처리 없이 정적 파일을 그대로 배포 |
