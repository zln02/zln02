<img src="assets/profile-grid.svg" align="right" width="130" alt="">

# 풀스택 개발자 · AI 업무 자동화

Java로 실습 화면부터 기록 저장까지 만들었습니다. Python으로 의심 문자 확인 서비스의 서버를 개발하고 배포했습니다. 지금은 교사가 수업 자료를 만들고 점검하는 과정을 자동화합니다.

[**포트폴리오**](https://zln02.github.io/)　·　[곁눈 체험](https://zln02.github.io/gyeotnun/)　·　[교사용 업무 안내](https://zln02.github.io/noan-ai/)　·　[이메일](mailto:wlsdud5035@gmail.com)

## 웹 개발

### [AI Workflow Lab](https://github.com/zln02/AI-Workflow-Lab)　<sub>Java · JSP · MySQL</sub>

여러 AI 도구에 질문하면 어느 프로젝트에서 어떤 답을 받았는지 찾기 어렵습니다. 질문과 답변을 함께 저장하고, 로그인한 사용자가 프로젝트별로 다시 볼 수 있도록 구현했습니다.

[질문 전송](https://github.com/zln02/AI-Workflow-Lab/blob/master/AI/user/lab/session.jsp#L686-L710) → [서버 처리](https://github.com/zln02/AI-Workflow-Lab/blob/master/WEB-INF/src/servlet/LabSessionServlet.java#L74-L100) → [저장](https://github.com/zln02/AI-Workflow-Lab/blob/master/WEB-INF/src/dao/LabSessionDAO.java#L15-L54) · [이력 조회](https://github.com/zln02/AI-Workflow-Lab/blob/master/WEB-INF/src/dao/LabSessionDAO.java#L74-L96)

### [곁눈](https://github.com/zln02/gyeotnun)　<sub>Python · FastAPI · PostgreSQL · AWS EC2</sub>

6인 팀에서 **서버와 데이터베이스 설계, 배포, 평가**를 맡았습니다. 팀원들이 근거 검색, 이미지 속 글자 인식, 개인정보 가리기, AI 지시문 작성과 앱 화면 구현을 담당했습니다.

서버는 정상 응답해도 AI가 새 질문을 만들지 못하는 일이 있었습니다. 기본 질문으로 대체된 비율을 추적하고 절반을 넘으면 [경고를 남기도록 했습니다](https://github.com/zln02/gyeotnun/blob/main/api/routers/dialogue.py#L52-L70). [별도 평가 30건 중 21건](https://github.com/zln02/gyeotnun/blob/main/docs/evaluation/기준선_확대평가셋_2026-08-11.md#L31-L38)에서 팀 서비스의 판단이 기준과 일치했습니다.

[43초 시연](https://zln02.github.io/gyeotnun/watch.html)　·　[예시 문자로 체험](https://zln02.github.io/gyeotnun/)　·　[운영 기록](https://github.com/zln02/gyeotnun/blob/main/docs/reports/2026-08-09_운영_LLM폴백_상태점검.txt)

<sub>서버 운영은 종료했습니다. 공개 체험에서는 예시 문자에 준비된 답을 보여 줍니다.</sub>

## AI 업무 자동화와 현장 적용 (AX)

- **[학교 AI 업무 도우미](https://github.com/zln02/noan-ai)**　중학교 교사 12명을 위한 사이트를 혼자 기획하고 운영합니다. 업무별 안내서 25장과 도구 46개를 정리하고 교원 연수를 두 차례 진행했습니다. [16개 페이지에서 작은 글씨를 점검해](https://github.com/zln02/noan-ai/blob/main/tools/ux-readability.py) 14픽셀 미만인 곳을 435곳에서 39곳으로 줄였습니다.
- **[교사 스튜디오](https://github.com/zln02/teacher-studio)**　수업 주제를 입력하면 게임이나 발표 자료를 만들고 글자 겹침과 학생 정보 입력란 등을 검사하는 [제작 도구 8개](https://github.com/zln02/teacher-studio/blob/main/docs/examples.md)를 혼자 기획하고 개발했습니다.
- **[AI-이음](https://zln02.github.io/#s10)**　3인 팀에서 관광 홍보 영상의 대본 작성, 영상 생성과 편집 단계를 서버에서 연결하고 운영과 결과 분석을 맡았습니다. 11월 현장 시험에서 참가자 9명 중 8명이 영상을 완성했습니다. 팀이 시험 제작한 10편은 별도 기록입니다.

<details>
<summary>업무 안내 · 태양계 퀴즈 · 관광 홍보 영상 제작 화면 보기</summary>

**학교 AI 업무 도우미**　교사가 업무를 선택해 단계별 안내와 예문을 확인합니다.

<img src="noan-demo.gif" width="660" alt="학교 업무를 선택하면 단계별 안내와 복사할 수 있는 예문이 나타나는 화면">

**교사 스튜디오**　“5학년 과학 시간에 쓸 태양계 퀴즈를 만들어 줘.”

<a href="https://github.com/zln02/teacher-studio"><img src="https://github.com/zln02/teacher-studio/raw/main/docs/gallery/ex-quiz-solar-system.gif" width="660" alt="교사 스튜디오에서 만든 태양계 퀴즈의 문제 선택과 정답 공개 화면"></a>

**AI-이음**　담당자가 대본의 출처와 AI 표시를 확인한 후 영상을 검토합니다.

<img src="ieum-flow.gif" width="660" alt="장소를 고르고 대본을 검토한 뒤 홍보 영상을 만들어 내려받는 네 단계">

</details>

<details>
<summary>데이터 분석과 기기 제어 프로젝트 · 수상과 교육 이력</summary>

- **[Urban Immune](https://github.com/zln02/urban-immune-system) · 감염병 조기경보 실험**　3인 팀에서 검증 기준을 정하고 예측 방법을 비교했습니다. 경보 점수 계산과 경보 여부를 판단하는 코드는 팀원이 작성했습니다. [실제 독감 검사 자료와 비교한 결과](https://github.com/zln02/urban-immune-system/blob/main/analysis/outputs/clinical_validation_real.json), 모델의 예측 오차가 최근 양성률을 그대로 쓰는 방법보다 컸습니다.
- **[ThinQ Workspace Sentinel](https://github.com/zln02/thinq-workspace-sentinel) · 가전 제어 시제품**　5인 팀장으로 문제 정의, 기술 설계와 발표를 맡았습니다. 두 단계 제어 코드는 백엔드 팀원이 구현했고, 팀은 공기청정기 한 종류의 작동과 복귀를 시연했습니다. [팀 역할표](https://github.com/zln02/thinq-workspace-sentinel/blob/main/README.md#L304-L310)

### 교육과 수상

컴퓨터공학 전공 · 중학교 AI교육 코디네이터(2026.09–)<br>
LG전자 DX School 5기 수료(992시간) · 정보처리기사 필기 합격

- **2026.09**　K-디지털 트레이닝 해커톤 아이디어상 · 곁눈
- **2026.06**　LG전자 DX School DX 프로젝트 장려상 · ThinQ Workspace Sentinel
- **2026.03**　LG전자 DX School CX 프로젝트 최우수상
- **2026.03**　한국능률협회 데이터로 미래를 그리는 AI 아이디어 공모전 대상 · Urban Immune

</details>
