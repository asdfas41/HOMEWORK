# 우리 반 숙제 체크 (Firebase 시작 프로젝트)

## 들어 있는 파일
- `index.html`: 다크 네이비 숙제 체크 웹앱
- `firestore.rules`: 학생/선생님 권한 규칙

## 중요: Firebase 설정이 필요해요
이 프로젝트는 여러 기기에서 실시간으로 공유하려고 Firebase를 사용합니다.
Firebase 프로젝트를 만든 뒤 웹 앱 설정값을 `index.html`의 `firebaseConfig`에 넣으세요.

## 계정 구조
- 선생님 1명: `users/{Firebase Auth UID}` 문서의 `role`을 `teacher`로 설정
- 학생 9명: 각자의 `users/{UID}` 문서에 `role: "student"` 설정
- `users` 문서 예시:
  `{ "name": "학생 이름", "role": "student" }`
- `members` 문서 예시:
  `{ "name": "학생 이름", "email": "Firebase Auth에 등록한 이메일" }`

로그인 화면에는 이메일 대신 `members`에 등록한 이름을 입력합니다.
Firebase Authentication에서 각 계정을 이메일/비밀번호 방식으로 미리 만들어야 합니다.
비밀번호는 Firestore에 저장하지 않습니다.

## 설정 순서
1. Firebase Console에서 프로젝트를 만들고 웹 앱을 추가합니다.
2. Authentication > Sign-in method에서 Email/Password를 켭니다.
3. Authentication > Users에서 선생님 1명과 학생 9명의 계정을 생성합니다.
4. Firestore Database를 만들고 `firestore.rules` 내용을 Rules 탭에 게시합니다.
5. 각 계정 UID를 확인해 `users` 컬렉션에 문서를 만듭니다.
   - 문서 ID는 UID와 정확히 같아야 합니다.
   - 선생님 문서: `name`, `role: "teacher"`
   - 학생 문서: `name`, `role: "student"`
6. `members` 컬렉션에 각 사람의 문서를 만들고 `name`, `email`을 입력합니다.
   - 문서 ID는 임의의 고유값이어도 됩니다.
   - 이름은 로그인 화면에 입력할 이름과 똑같아야 합니다.
7. `index.html`의 Firebase 설정값을 채웁니다.
8. VS Code에서 Live Server 등 로컬 웹 서버로 실행하거나 HTTPS 호스팅에 배포합니다.

## 보안 메모
- Firestore Rules는 학생이 숙제 등록/삭제나 다른 사람의 완료 기록 변경을 못 하게 막습니다.
- 학생 이름과 완료 현황이 반 전체에 공개되므로 선생님과 학급의 허락을 받고 사용하세요.
- 실제 학생 이름, 비밀번호, 개인 연락처를 코드나 공개 저장소에 올리지 마세요.
- 이 예제는 이메일/비밀번호 로그인을 사용하지만, 화면에서는 이름으로 계정을 찾습니다.
