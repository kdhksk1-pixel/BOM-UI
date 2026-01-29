BOM -> 견적 요청서



\## 사용 기술 (Tech Stack)

\- \*\*Language\*\*: Python 3.x

\- \*\*Frontend\*\*: HTML, CSS

\- \*\*Tools\*\*: VS Code



\## 주요 기능

\- 메인 화면: 서비스 접속 및 안내 (index.html)

\- 주문 목록: 현재 주문 내역 확인 (order\_list.html)

\- 결과 확인: 처리된 데이터 결과 조회 (result.html)

\- 처리 성공: 작업 완료 메시지 출력 (success.html)



\## 프로젝트 구조 (File Structure)

DB

├── templates/          # HTML 템플릿 폴더

│   ├── index.html      # 메인 페이지

│   ├── order\_list.html # 주문 목록 페이지

│   ├── result.html     # 결과 확인 페이지

│   └── success.html    # 성공 메시지 페이지

└── app.py              # 메인 애플리케이션 실행 파일



\## 실행 방법

이 프로젝트를 로컬 환경에서 실행하려면 Python이 설치.

1\. 필수 라이브러리 설치

&nbsp;  ```bash

&nbsp;  pip install flask



2\. 서버 실행

python app.py



3\. 웹 브라우저 접속 브라우저 주소창에 아래 주소를 입력하여 접속.

http://127.0.0.1:5000

