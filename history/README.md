# HandsUp 개발 과정

팀 저장소의 최종본에 포함되지 않았던 20개 커밋을 개인 저장소의 `main`에 병합했습니다. 여러 시점의 코드가 같은 경로를 사용해 [서버](../server/), [로그인](../Login/), [클라이언트](../client/) 폴더에는 각각의 최종본을 유지했습니다.

아래 폴더에는 각 작업에서 변경한 소스 중 최종본과 다른 파일만 담았습니다. 설정, 의존성, 번들까지 필요하다면 오른쪽 링크에서 해당 시점의 전체 파일을 볼 수 있습니다.

| 구현 | 주요 변경점 | 전체 파일 |
| --- | --- | --- |
| [초기 미디어 서버](./server/pr-1/server/app.js) | HTTPS 연결, 방 입장, WebRTC 전송 처리 | [서버 PR #1](https://github.com/Fsbsnw/KraftonJungle-HandsUp/tree/pr/server/1) |
| [방 목록과 입장 화면](./server/heekyoung1/) | 방별 참가자 수 조회, 연결 해제 시 빈 방 정리 | [server/heekyoung1](https://github.com/Fsbsnw/KraftonJungle-HandsUp/tree/archive/server/heekyoung1) |
| [서버 연결 설정](./server/test1/) | Express와 Socket.IO의 CORS 설정, 미디어 워커 관리 | [server/test1](https://github.com/Fsbsnw/KraftonJungle-HandsUp/tree/archive/server/test1) |
| [로그인 통합 실험](./server/login/) | 카카오 로그인과 DynamoDB 조회를 게임 서버에서 처리 | [server/login](https://github.com/Fsbsnw/KraftonJungle-HandsUp/tree/archive/server/login) |
| [오디오와 방 목록 UI](./client/heekyoung/src/) | 웹캠 오디오 트랙 전송, 방 목록 화면과 스타일 변경 | [클라이언트 PR #2](https://github.com/Fsbsnw/KraftonJungle-HandsUp/tree/pr/client/2) |
