<img src="assets/profile-grid.svg" align="right" width="168" alt="zln02">

# 신입 백엔드 개발자

**Python · FastAPI · PostgreSQL**　/　Docker · nginx · AWS EC2

의심 문자 확인 서비스 **곁눈**에서 API와 데이터베이스를 설계하고 서버를 AWS EC2에 배포했습니다. AI가 질문을 만들지 못할 때를 감지하기 위해 **기본 질문으로 대체된 비율**을 추적했습니다. 이 비율이 절반을 넘으면 운영 기록에 경고가 남습니다.

[**포트폴리오**](https://zln02.github.io/)　·　[서버 코드](https://github.com/zln02/gyeotnun/blob/main/api/main.py#L54-L67)　·　[경고 처리 코드](https://github.com/zln02/gyeotnun/blob/main/api/routers/dialogue.py#L52-L70)　·　[운영 기록](https://github.com/zln02/gyeotnun/blob/main/docs/reports/2026-08-09_운영_LLM폴백_상태점검.txt)　·　[이메일](mailto:wlsdud5035@gmail.com)

## [곁눈](https://github.com/zln02/gyeotnun) · 의심 문자 확인 서비스

의심스러운 문자를 받은 사람이 공식 자료와 확인 질문을 보고 직접 판단하도록 돕습니다. **6인 팀에서 API와 데이터베이스 설계, 서버 배포, 평가를 맡았습니다.** 팀원들은 근거 검색, 이미지 속 글자 인식, 개인정보 가리기, AI 지시문 작성과 화면 구현을 맡았습니다.

| 맡은 일 | 구현과 검증 | 코드·기록 |
| --- | --- | --- |
| 요청 처리 | FastAPI로 팀원이 만든 기능을 연결하고, 개인정보를 가린 문자만 PostgreSQL에 저장하도록 설계했습니다. | [저장 절차](https://github.com/zln02/gyeotnun/blob/main/api/routers/checks.py#L143-L160) |
| 운영 데이터 관리 | 운영 기록이 잘못 삭제된 뒤, 예상 건수와 실제 건수가 일치하고 백업 복원에 성공해야 삭제할 수 있는 도구를 만들었습니다. | [삭제 전 검사](https://github.com/zln02/gyeotnun/blob/main/api/tools/delete_rows.py#L132-L179) |
| 서비스 평가 | 개발에 쓰지 않은 문자 **30건 중 21건**에서 팀 서비스의 판단이 평가 기준과 일치했습니다. | [평가 결과표](https://github.com/zln02/gyeotnun/blob/main/docs/evaluation/기준선_확대평가셋_2026-08-11.md#L31-L38) |

[43초 소개 영상](https://zln02.github.io/gyeotnun/watch.html)　·　[예시 문자로 체험](https://zln02.github.io/gyeotnun/)　·　[서비스 화면](https://zln02.github.io/#s6)

<sub>서버 운영은 종료했습니다. 체험 페이지는 예시 문자에 미리 준비한 결과를 보여 줍니다.</sub>

<details>
<summary>초기·확대 평가의 채점 기준과 결과</summary>

평가 사례를 30건에서 120건으로 늘렸습니다. 두 평가에서 음성 8건씩을 제외하고 채점했습니다. 초기에는 22건 중 21건, 확대 후에는 112건 중 80건이 기준과 일치했습니다. 사례 구성이 달라 이 수치만으로 성능 변화를 판단하기 어렵습니다.

</details>

## 학교 업무 지원과 영상 제작

### [학교 AI 업무 도우미](https://zln02.github.io/noan-ai/) · 단독 개발·운영

중학교 교사 12명이 수업 준비와 행정 업무에 쓸 도구를 찾도록 사이트를 기획하고 개발했습니다. 업무별 안내서 25장과 AI 도구 46개의 사용법을 정리하고 교원 연수를 두 차례 진행했습니다.

16개 페이지에서 14픽셀보다 작은 글씨가 표시된 위치를 측정했습니다. 글자 크기를 조정한 뒤 다시 세어 보니 **435곳에서 39곳**으로 줄었습니다.

[사이트 코드](https://github.com/zln02/noan-ai)　·　[글자 크기 측정 코드](https://github.com/zln02/noan-ai/blob/main/tools/ux-readability.py)　·　[업무 선택 화면](https://zln02.github.io/#s7)

### [교사 스튜디오](https://github.com/zln02/teacher-studio) · 단독 기획·개발

교사가 원하는 수업 자료를 설명하면 Claude나 Codex가 제작 도구 8개 중 필요한 도구를 골라 자료를 만듭니다. 글자가 겹치거나 학생 정보를 입력하는 칸이 있는지 자동으로 점검합니다. [제작 예시와 점검 기록](https://github.com/zln02/teacher-studio/blob/main/docs/examples.md)

<details>
<summary>학교 업무 도우미와 태양계 퀴즈 시연 보기</summary>

**학교 AI 업무 도우미**　교사가 업무를 선택해 단계별 안내와 예문을 확인합니다.

<img src="noan-demo.gif" width="660" alt="학교 업무를 선택하면 단계별 안내와 복사할 수 있는 예문이 나타나는 화면">

**교사 스튜디오**　“5학년 과학 시간에 쓸 태양계 퀴즈를 만들어 줘.”

<a href="https://github.com/zln02/teacher-studio"><img src="https://github.com/zln02/teacher-studio/raw/main/docs/gallery/ex-quiz-solar-system.gif" width="660" alt="교사 스튜디오에서 만든 태양계 퀴즈의 문제 선택과 정답 공개 화면"></a>

</details>

### [AI-이음](https://zln02.github.io/#s10) · 관광 홍보 영상 제작

3인 팀에서 대본 작성부터 영상 생성과 편집까지 각 단계를 서버에서 연결하고, 서버 운영과 결과 분석을 맡았습니다. [11월 현장 시험](https://zln02.github.io/#s11)에서 참가자 **9명 중 8명**이 영상을 완성했습니다. 팀이 별도로 시험 제작한 영상은 10편입니다.

<details>
<summary>관광지 선택부터 영상 내려받기까지 시연 보기</summary>

담당자가 대본의 출처와 AI 표시를 확인하고 영상을 검토합니다. 서비스 코드는 비공개입니다.

<img src="ieum-flow.gif" width="660" alt="장소를 고르고 대본을 검토한 뒤 홍보 영상을 만들어 내려받는 네 단계">

</details>

## 그 밖의 프로젝트

- **[Urban Immune](https://github.com/zln02/urban-immune-system) · 감염병 조기경보 실험**　3인 팀에서 검증 기준을 정하고 예측 방법을 비교했습니다. 경보 점수 계산과 경보 여부를 판단하는 코드는 팀원이 작성했습니다. [실제 독감 검사 자료와 비교한 결과](https://github.com/zln02/urban-immune-system/blob/main/analysis/outputs/clinical_validation_real.json), 모델의 예측 오차가 최근 양성률을 그대로 쓰는 방법보다 컸습니다.
- **[ThinQ Workspace Sentinel](https://github.com/zln02/thinq-workspace-sentinel) · 가전 제어 시제품**　5인 팀장으로 문제 정의, 기술 설계와 발표를 맡았습니다. 두 단계 제어 코드는 백엔드 팀원이 구현했고, 팀은 공기청정기 한 종류의 작동과 복귀를 시연했습니다. [팀 역할표](https://github.com/zln02/thinq-workspace-sentinel/blob/main/README.md#L304-L310)
- **[Quant Agent](https://github.com/zln02/quant-agent) · 자동매매 실험**　혼자 설계하고 개발해 약 4개월간 운영한 뒤 2026년 6월에 종료했습니다. 외부 AI 서비스의 사용 한도가 소진되자 자동매매가 중단된 원인과 수정 과정을 [운영 회고](https://github.com/zln02/quant-agent/blob/main/docs/RETROSPECTIVE.md)에 기록했습니다.

## 교육과 수상

컴퓨터공학 전공 · 중학교 AI교육 코디네이터(2026.09–)<br>
LG전자 DX School 5기 수료(992시간) · 정보처리기사 필기 합격

- **2026.09**　K-디지털 트레이닝 해커톤 아이디어상 · 곁눈
- **2026.06**　LG전자 DX School DX 프로젝트 장려상 · ThinQ Workspace Sentinel
- **2026.03**　LG전자 DX School CX 프로젝트 최우수상
- **2026.03**　한국능률협회 데이터로 미래를 그리는 AI 아이디어 공모전 대상 · Urban Immune
