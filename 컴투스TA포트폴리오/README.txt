컴투스 TA 지원 포트폴리오 (인공지능 기말과제)

[웹페이지 실행 방법]
1. 압축을 풉니다. (index.html, img, lib, analysis 폴더가 같은 위치에 있어야 합니다.)
2. index.html을 더블클릭하면 브라우저(Chrome 권장)에서 열립니다. 별도 설치는 필요 없습니다.
   - XAMPP로 보려면 폴더 전체를 htdocs에 복사하고 http://localhost/폴더이름/ 으로 접속합니다.
   - 차트 라이브러리는 lib 폴더에 포함되어 있어 인터넷 없이도 차트가 표시됩니다.
     (웹 글꼴만 인터넷이 필요하며, 없으면 기본 글꼴로 표시됩니다.)

[파이썬 분석 코드 실행 방법]
- 파일: analysis/com2us_ir_analysis.ipynb  (데이터: analysis/data/*.csv)
- 로컬: analysis 폴더에서 노트북을 열고 위에서부터 차례로 실행합니다. (pandas, matplotlib 필요)
- Google Colab: 노트북과 data 폴더를 업로드한 뒤 위에서부터 차례로 실행합니다. 한글 글꼴 패키지는 첫 셀에서 자동 설치됩니다.
- 실행 결과(그림 4장, 표 2개)는 analysis/outputs 폴더에 저장되며, 제출본 노트북에는 실행 결과가 이미 포함되어 있습니다.

[폴더 구성]
index.html                 포트폴리오 웹페이지
img/                       로고와 게임 이미지 (컴투스 공식 이미지, 출처는 웹페이지 하단 참고)
lib/chart.umd.js           차트 라이브러리 Chart.js 4.4.1 (MIT 라이선스)
analysis/                  파이썬 분석 코드, 데이터 원본(csv), 결과물

[데이터 출처]
웹페이지 하단 '출처' 목록과 analysis/data/README.txt를 참고하세요.
2026년 1분기·3분기 수치는 IR 원본이 아니라 언론 보도 수치입니다.
