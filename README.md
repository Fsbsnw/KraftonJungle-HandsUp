# HandsUp

웹캠 앞에서 손을 움직여 화면 속 런치패드를 치는 실시간 기억력 대전 게임입니다. 상대가 친 순서를 그대로 따라 한 뒤 한 칸을 더 치면 상대에게 차례가 넘어갑니다.

**크래프톤 정글 2기 최종 프로젝트** · 2023. 6. 29. – 8. 12. · 서버 개발 [Fsbsnw](https://github.com/Fsbsnw)

[최종 발표 시연 영상](https://youtu.be/omoCHSM-2M0) · [발표 자료 PDF](./.github/public/HandsUp-발표자료.pdf) · [포스터](./.github/public/HandsUp-포스터.jpg) · [전체 화면 자료](./.github/public/)

![HandsUp 게임 화면](./.github/public/HandsUp-게임화면.png)

## 서버 코드 둘러보기

| 기능 | 코드 | 동작 |
| --- | --- | --- |
| 방과 미디어 연결 | [server/app.js](./server/app.js) | Socket.IO의 `/mediasoup`에서 참가자를 방에 연결하고 mediasoup으로 WebRTC 스트림을 중계합니다. 마지막 참가자가 나가면 방을 정리합니다. |
| 게임 데이터 | [server/app.js](./server/app.js) | `/data`에서 `get_game_data` 이벤트를 받아 다른 클라이언트에 `send_game_data`로 전달합니다. |
| 방 목록 | [server/routers/router.js](./server/routers/router.js) | Express의 `GET /testdata`로 현재 방 목록을 반환합니다. |
| 로그인과 회원 정보 | [Login/server.js](./Login/server.js) | 카카오 로그인과 프로필 조회를 처리하고 AWS SDK로 DynamoDB에 접근합니다. |

## 프로젝트 구성

[KJ2B-HandsUp](https://github.com/KJ2B-HandsUp) 팀의 공개 저장소 5개를 한곳에 보관한 개인 아카이브입니다. 각 폴더에는 해당 저장소의 `main` 브랜치 파일이 들어 있습니다.

| 폴더 | 내용 | 개발 이력 |
| --- | --- | --- |
| [server](./server/) | Node.js, Express, Socket.IO, mediasoup 기반 게임 서버 | [서버 커밋](https://github.com/Fsbsnw/KraftonJungle-HandsUp/commits/archive/server/main) |
| [Login](./Login/) | 카카오 로그인 및 회원 정보 API | [로그인 커밋](https://github.com/Fsbsnw/KraftonJungle-HandsUp/commits/archive/Login/main) |
| [client](./client/) | React, TypeScript, MediaPipe 기반 게임 클라이언트 | [클라이언트 커밋](https://github.com/Fsbsnw/KraftonJungle-HandsUp/commits/archive/client/main) |
| [HandsUp-fe](./HandsUp-fe/) | 초기 프런트엔드와 손동작 인식 프로토타입 | [초기 개발 커밋](https://github.com/Fsbsnw/KraftonJungle-HandsUp/commits/archive/HandsUp-fe/main) |
| [.github](./.github/) | 팀 소개, 스크린샷, 포스터, 발표 자료 | [문서 커밋](https://github.com/Fsbsnw/KraftonJungle-HandsUp/commits/archive/github/main) |

## 팀

[팀 소개 원문](./.github/profile/README.md)에 기록된 역할입니다.

| 팀원 | 담당 |
| --- | --- |
| [Fsbsnw](https://github.com/Fsbsnw) | 미디어 서버, 데이터베이스 관리, UI/UX |
| [heekyoung2000](https://github.com/heekyoung2000) | 미디어 서버 구축, UI/UX |
| [cocomodo](https://github.com/cocomodo) | 소셜 로그인, 회원 정보 데이터베이스 관리 |
| [KimCookieYa](https://github.com/KimCookieYa) | 게임 제작, UI/UX, 모션 인식 모델 |

## 원본 이력 찾기

- [브랜치 11개](https://github.com/Fsbsnw/KraftonJungle-HandsUp/branches/all)를 `archive/저장소/브랜치`에 보관했습니다. 원본 `.github`의 브랜치 경로는 `archive/github/main`입니다.
- [풀 리퀘스트 15건](./PULL_REQUESTS.md)의 마지막 커밋을 `pr/저장소/번호` 태그로 남겼습니다.
- 모든 보관 브랜치와 PR의 이력을 이 저장소의 `main`에 병합했습니다. 최종본과 다른 [초기 서버 및 클라이언트 구현](./history/)도 비교할 수 있습니다.
- 과거 서버 이력에서 인증 정보를 제거했습니다. 이 과정에서 서버 커밋 29개의 해시가 변경되었으며, 그중 8개의 기존 서명은 유지되지 않았습니다. 모든 커밋의 작성자, 시각, 메시지와 병합 관계는 보존했습니다.

당시 배포 주소와 빌드 결과물도 원본 그대로 포함되어 있습니다. 다시 실행할 때는 서버 주소와 인증 설정을 현재 환경에 맞게 변경해야 합니다.
