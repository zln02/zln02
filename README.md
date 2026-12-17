<img src="assets/profile-grid.svg" align="right" width="112" alt="">

# 박진영 · Python 기반 AI 서비스 개발자

영상 제작과 교사 업무를 자동화합니다. Python과 FastAPI로 서버를 만들고, JavaScript로 교사용 화면을 구현했습니다. AI가 만든 결과를 어떻게 확인할지까지 설계합니다.

[**포트폴리오**](https://zln02.github.io/)　·　[곁눈 체험](https://zln02.github.io/gyeotnun/)　·　[교사용 업무 안내](https://zln02.github.io/noan-ai/)　·　[이메일](mailto:wlsdud5035@gmail.com)

## 담당자가 대본을 승인하면 영상 제작을 시작합니다

**[AI-이음](https://zln02.github.io/#s10)**　3인 팀에서 관광 홍보 영상의 대본 작성, 영상 생성과 편집 단계를 서버에서 연결하고 운영과 결과 분석을 맡았습니다. 11월 현장 시험에서 참가자 9명 중 8명이 영상을 완성했습니다. 팀이 시험 제작한 10편은 별도 기록입니다.

[영상 제작 화면](https://zln02.github.io/#s11)　·　[서비스 기획과 검토 절차](https://zln02.github.io/ai-ieum-site/)

## 서버가 응답했는데, AI는 제 역할을 했을까?

**[곁눈](https://github.com/zln02/gyeotnun)**에서 AI 사용 한도가 소진된 구간에 질문 생성 요청 13건이 모두 미리 준비한 질문으로 대체됐습니다. 서버는 계속 응답했습니다. 기본 질문이 얼마나 자주 나오는지 세어 [경고를 기록했습니다](https://github.com/zln02/gyeotnun/blob/main/api/routers/dialogue.py#L52-L70).

6인 팀에서 **서버 API, 데이터베이스 설계, 배포와 평가**를 맡았습니다. 근거 검색, 이미지 속 글자 인식, 개인정보 가리기, AI 지시문과 앱 화면은 팀원이 담당했습니다. 서버 운영은 종료했습니다.

**후속 실험**　같은 모의 요청 8건을 두 곳에 나눠 보내면 각 4건이라 경고가 없습니다. 합쳐 세면 5번째에 경고가 뜹니다. Python과 SQLite로 이 차이를 재현하고, 중복 요청과 잘못된 입력도 검사했습니다.

[**요청 한 건씩 재생**](https://zln02.github.io/#replay)　·　[실험과 테스트](https://github.com/zln02/gyeotnun/tree/main/api/quality_replay)　·　[기존 함수와 비교](https://github.com/zln02/gyeotnun/blob/main/api/tools/compare_quality_replay.py)　·　[당시 운영 기록](https://github.com/zln02/gyeotnun/blob/main/docs/reports/2026-08-09_운영_LLM폴백_상태점검.txt)

## 보고서의 그래프와 요약을 따로 검사합니다

**[교사 스튜디오](https://github.com/zln02/teacher-studio)**는 교사가 수업 자료를 만들고 점검하는 도구 8개를 혼자 기획·개발한 프로젝트입니다. 합성 설문 84건을 다시 계산하면 안전 항목의 평균은 4.33점입니다. 그래프의 4.33점과 요약의 4.3점을 각각 4.2점으로 바꾼 두 사본에서 오류를 따로 찾아냈습니다.

[**오류를 넣고 확인하는 테스트**](https://github.com/zln02/teacher-studio/blob/main/tools/test_report_integrity.py)　·　[보고서 검사 코드](https://github.com/zln02/teacher-studio/blob/main/skills/teacher-data/scripts/check_report.py#L155-L223)　·　[수업 자료 예시](https://zln02.github.io/#s5)

**LLM 평가 일괄 처리**　수업자료 과제 8개를 네 조건으로 비교했습니다. Python으로 최대 두 작업을 동시에 실행하고, 다시 시작할 때 완료한 작업은 건너뜁니다. [작업 기록과 재시도](https://github.com/zln02/teacher-studio/blob/main/docs/research/ceiling-eval-2026-11/raw/orch.py#L329-L354) · [동시 실행](https://github.com/zln02/teacher-studio/blob/main/docs/research/ceiling-eval-2026-11/raw/orch.py#L431-L448) · [과제마다 달랐던 결과](https://github.com/zln02/teacher-studio/blob/main/docs/research/ceiling-eval-2026-11/README.md)

<sub>곁눈 후속 실험과 보고서 테스트는 2026년 12월에 Codex의 도움을 받아 합성 데이터로 진행했습니다.</sub>

## 교사용 웹 도구와 현장 연수

- **[학교 AI 업무 도우미](https://github.com/zln02/noan-ai)**　중학교 교사 12명을 위한 사이트를 혼자 기획하고 운영합니다. 업무별 안내서 25장과 도구 46개를 정리하고 교원 연수를 두 차례 진행했습니다. [16개 페이지에서 작은 글씨를 점검해](https://github.com/zln02/noan-ai/blob/main/tools/ux-readability.py) 14픽셀 미만인 곳을 435곳에서 39곳으로 줄였습니다.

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
- **[ThinQ Workspace Sentinel](https://github.com/zln02/thinq-workspace-sentinel) · 가전 제어 시제품**　5인 팀장으로 문제 정의, 기술 설계와 발표를 맡았습니다. 두 단계 제어 코드는 백엔드 팀원이 구현했고, 팀은 공기청정기 한 종류의 작동과 복귀를 시연했습니다. [팀 역할표](https://github.com/zln02/thinq-workspace-sentinel#readme)

- **[AI Workflow Lab](https://github.com/zln02/AI-Workflow-Lab) · Java 학습 프로젝트**　JSP 화면에서 질문과 답변을 보내고 Java 서버에서 MySQL에 저장·조회하는 과정을 구현했습니다.

### 교육과 수상

컴퓨터공학 전공 · 중학교 AI교육 코디네이터(2026.09–)<br>
LG전자 DX School 5기 수료(992시간) · 정보처리기사 필기 합격

- **2026.09**　K-디지털 트레이닝 해커톤 아이디어상 · 곁눈
- **2026.06**　LG전자 DX School DX 프로젝트 장려상 · ThinQ Workspace Sentinel
- **2026.03**　LG전자 DX School CX 프로젝트 최우수상
- **2026.03**　한국능률협회 데이터로 미래를 그리는 AI 아이디어 공모전 대상 · Urban Immune

</details>
