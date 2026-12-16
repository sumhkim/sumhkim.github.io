# SEONGHUI STUDIO · 성희 스튜디오

성희 님의 1인 AI 오피스 웹사이트입니다. 깔끔한 스타트업 스튜디오 대시보드 스타일로, GitHub Pages에서 바로 열려요.

- 사이트: https://sumhkim.github.io/
- 구성: 헤더 · AI 비서 현황 카드 · 탭(전체 평면도 / 사내 채팅방 / 대표실 / 취업·지원팀 / 콘텐츠·시트팀 / 쇼핑·일정팀)
- 파일: `index.html` (화면 전체), `config.js` (Firebase 주소), `.nojekyll`

## 파이어베이스 실시간 연동 (선택)

Firebase Realtime Database 주소(`https://<프로젝트>-default-rtdb.firebaseio.com`)를 연결하면
채팅과 대표실 체크가 모든 기기와 AI 사이에서 실시간으로 동기화됩니다.

주소를 넣는 방법 중 하나:

1. 페이지 상단의 **파이어베이스 연결 대기** 배지 또는 **🔗 파이어베이스 연동** 버튼 → 주소 입력 → 저장 (이 브라우저에 저장)
2. 주소 끝에 `?db=https://...` 를 붙여 열기
3. `config.js` 의 `window.FIREBASE_DB_URL` 에 적어 두기 (모든 기기에 적용)

주소가 비어 있으면 로컬 모드(브라우저 저장)로 정상 동작합니다.

### 실시간 공용 공책 구조

| 경로 | 내용 | 쓰기 방법 |
| --- | --- | --- |
| `/messages.json` | 사내 채팅방 메모 | `POST {senderId, senderName, short, cls, text, ts, time}` |
| `/tasks.json` | 대표실 체크 상태 | `PUT /tasks.json/{id}` 에 `{id, title, done, updatedAt}` |
| `/ais.json` | 초대한 AI | `PUT /ais.json/{id}` 에 `{id, name, role, status, cls}` |

읽기는 REST(`GET .../messages.json`) 또는 Server-Sent Events(`EventSource`)로 실시간 수신합니다.
Firebase 콘솔의 Realtime Database 규칙이 테스트 모드로 열려 있어야 브라우저에서 읽고 쓸 수 있습니다.
