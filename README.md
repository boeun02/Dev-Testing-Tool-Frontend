# Developer Testing Tool — Frontend

개발 중 자주 쓰는 포트 확인과 API 요청 테스트를 한 화면에서 할 수 있게 만든 웹 도구의 프론트엔드입니다. (2024.11)
백엔드: [backend_developer_testing_tool](https://github.com/boeun02/backend_developer_testing_tool)

## 기능
- **포트 체크**: IP와 포트를 입력하면 백엔드를 통해 열림/닫힘 여부와 해당 포트의 서비스명을 표시
- **API 테스트**: HTTP 메서드(GET/POST/PUT/DELETE), URL, 요청 본문을 입력해 요청을 보내고 응답 확인
- **PDF 저장**: 테스트 결과 화면을 PDF로 저장 (html2pdf.js)
- 타이틀을 클릭하면 팩맨 미니게임이 열리는 이스터에그

## 기술 스택
HTML · CSS · JavaScript (Fetch API) · html2pdf.js

## 실행
백엔드를 `localhost:8080`에 띄운 뒤 `HTML.html`을 브라우저(또는 Live Server)로 엽니다.
