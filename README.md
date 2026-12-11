# 가온누리 덱 모음

로스트소드 가온누리 길드의 덱(택틱) 모음 웹앱입니다.

- 주소: https://ferencebw.github.io/lostsword_gaonnuri/
- 화면: `index.html` 파일 하나 (GitHub Pages)
- 서버: 구글 시트 "가온누리 정보 모음"에 딸린 Apps Script 웹앱 (`index.html` 안의 `API_URL`)
- 데이터: 같은 구글 시트 / 이미지: 구글 드라이브

## 고치는 방법

- 화면: 이 저장소의 `index.html`을 같은 경로로 커밋하면 1~2분 안에 반영됩니다.
- 서버(Code.gs): Apps Script 편집기에서 고친 뒤 "배포 > 배포 관리 > 연필 > 새 버전 > 배포"를 해야 반영됩니다. 이렇게 하면 웹앱 주소가 바뀌지 않습니다.
- 비밀번호: Apps Script 편집기 > 프로젝트 설정 > 스크립트 속성 (`VIEW_PW`, `ADMIN_PW`). 이 저장소에는 넣지 않습니다.
