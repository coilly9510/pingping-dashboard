# 핑핑 — 이벤트 · 재정목표 통합 웹

혜진 님과 성수핑 님의 이벤트·재정목표 대시보드를 한 장으로 합친 **단일 HTML 파일**입니다.
`index.html` 하나만 있으면 서버·빌드 없이 어디서든(파일 열기, GitHub Pages, 정적 호스팅) 동작합니다.

## 1. 로그인

- 아이디 `pingping` / 비밀번호는 코드 상단 `PW_HASH`(SHA-256)와 비교합니다. 평문 비밀번호는 파일에 저장하지 않습니다.
- 로그인 상태는 `sessionStorage`에만 남아 **탭을 닫으면 풀립니다.** 우측 상단 전원 아이콘으로 로그아웃할 수 있습니다.
- 프론트엔드 화면 잠금일 뿐, 서버 인증이 아닙니다. (아래 보안 안내 참고)

비밀번호를 바꾸려면 새 비밀번호의 SHA-256을 구해 `PW_HASH` 값을 바꾸면 됩니다.

```bash
python3 -c "import hashlib;print(hashlib.sha256(b'새비밀번호').hexdigest())"
```

## 2. 실시간 동기화 (Firebase Realtime Database REST)

코드 상단의 `FIREBASE_CONFIG.databaseURL`에 DB 주소가 들어 있습니다.

```js
var FIREBASE_CONFIG = {
  databaseURL: "https://pingping-7274b-default-rtdb.firebaseio.com"
};
```

- 앱 안 **⋯ → 동기화 설정**에서 주소를 바꾸거나 이 기기만 로컬 저장으로 되돌릴 수 있습니다.
- 데이터는 DB의 `pingping/` 아래에 저장됩니다. (`events/{id}`, `finance/scalars/{작성자}`, `finance/debts|inflows|txs/{id}`)
- 구독은 `EventSource`로 `GET /pingping.json` 스트림을 열어 `put`/`patch` 이벤트를 받고, 저장은 순수 `fetch`의 `PUT`/`DELETE`로 합니다. **외부 CDN·SDK 의존이 없습니다.**
- DB 주소가 없거나 연결이 끊기면 `localStorage`에 저장하고, 화면 상단에 "동기화 DB 연결 전 — 현재 이 브라우저에만 저장됩니다" 배너를 띄웁니다. 연결되면 초록 점과 **실시간 동기화 중** 표시가 뜹니다.
- 두 사람이 같은 주소를 넣으면 폰·PC·성수핑 님 화면이 실시간으로 맞춰집니다. (다른 탭끼리도 `storage` 이벤트로 맞춥니다.)

## 3. 배포 (GitHub Pages)

이 사이트는 공개 저장소 **`coilly9510/pingping-dashboard`** 의 `main` 브랜치 루트에 올라가 있습니다.

- 주소: **https://coilly9510.github.io/pingping-dashboard/**
- Pages 최초 1회만: 저장소 **Settings → Pages → Source: Deploy from a branch → Branch: `main`, 폴더 `/ (root)` → Save**
- 저장소에 `.nojekyll` 이 있어 빌드 처리 없이 올린 파일이 그대로 배포됩니다. (올린 뒤 1~2분 소요)

`index.html`은 상대 경로만 쓰므로 루트든 하위 폴더든 그대로 동작합니다.

## 4. 보안 안내 (중요)

- 현재 DB는 **테스트 모드**로 만들어져 있어 주소를 아는 사람은 누구나 읽고 쓸 수 있습니다. GitHub Pages에 공개하면 소스에서 DB 주소를 볼 수 있습니다.
- 이 앱의 로그인은 화면 잠금용이라 DB 접근을 막지 못합니다. **소득·대출 같은 민감한 금액을 넣기 전에** Firebase 콘솔 → Realtime Database → 규칙에서 접근을 제한하거나, Firebase Authentication(익명/이메일) 토큰을 REST 요청에 붙이도록 바꾸는 것을 권합니다.
- 기본 규칙을 그대로 잠그면(`".read": false, ".write": false`) 동기화가 멈춥니다. 인증을 붙인 뒤 잠그세요.

## 5. 데이터

- 초기 시드: 2026-12-17 기준 응모 완료 29건 + 대기 4건.
- 이벤트: 제목·주최·종류·마감일·발표일·경품·원문 링크·상태(대기/응모/수령)·메모. 추가·수정·삭제, 캘린더·검색·필터·정렬·수령 기록·집계 제공.
- 재정: 작성자별 비상금·저축 목표·목표일, 대출(분류·잔액·금리·월 상환), 들어올 돈(받음 체크), 입출금 기록(잔액 반영). 모두 추가·수정·삭제 가능.
- 작성/보기 컨트롤: 작성자는 새 항목의 주인, 보기는 목록을 그 사람 몫만 필터합니다.

## 6. 검증

Playwright(Chromium)로 360/390/430/1280px × 라이트/다크에서 로그인 실패·성공, 이벤트·재정 CRUD와 체크, 가로 스크롤 0, 콘솔 에러 0을 확인했고, 두 브라우저 사이의 실시간 추가·수정·삭제 반영도 확인했습니다.
