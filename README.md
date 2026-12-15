![작은 칸으로 그린 zln02](assets/profile-grid.svg)

# AI 서비스 · 백엔드 개발자

선생님이 수업 자료를 만들고, 지역 홍보 담당자가 영상을 완성하는 과정을 돕습니다.  
Python과 FastAPI로 서비스를 만들고 배포합니다. 현장 시험을 통해 사용자가 별도 지원 없이 작업을 완료할 수 있는지 확인합니다.

[**화면으로 보는 포트폴리오 ↗**](https://zln02.github.io/)　·　[곁눈 43초 시연](https://zln02.github.io/gyeotnun/watch.html)　·　[메일 보내기](mailto:wlsdud5035@gmail.com)

## 대표 작업

### 01　한 문장으로 만드는 수업 자료

“5학년 과학 시간에 쓸 태양계 퀴즈를 만들어 줘.”

[교사 스튜디오](https://github.com/zln02/teacher-studio)는 요청에 맞는 제작 도구를 골라 수업 자료를 만듭니다. 제작 도구 **8개**와 자동 점검 **4개**를 구성했습니다.

<a href="https://github.com/zln02/teacher-studio"><img src="https://github.com/zln02/teacher-studio/raw/main/docs/gallery/ex-quiz-solar-system.gif" width="660" alt="교사 스튜디오에서 만든 태양계 퀴즈의 문제 선택과 정답 공개 화면"></a>

### 02　의심 문자 확인을 돕는 서비스

[곁눈](https://github.com/zln02/gyeotnun)은 의심스러운 문자를 받았을 때 공식 자료와 확인 질문을 함께 보여 줍니다. 6인 팀에서 API·데이터베이스·배포와 평가를 맡았습니다.

평가 자료를 30건에서 120건으로 늘렸습니다. 초기 30건 중 22건을 채점했을 때 95.5%였던 일치율은 확대 평가에서 **71.4%**, 별도 30건에서 **70.0%**였습니다. [평가 방법과 한계](https://github.com/zln02/gyeotnun#readme) · [예시 문자로 체험](https://zln02.github.io/gyeotnun/)

### 03　관광 홍보 영상 제작과 현장 검증

**AI-이음**에서 장소 선택부터 대본 검토, 영상 제작, 다운로드까지 연결했습니다. 3인 팀에서 제작 과정과 서버 운영, 성과 분석을 맡았습니다. 11월 현장 시험에서 참가자 **9명 중 8명**이 별도 도움 없이 영상을 완성했습니다.

<details>
<summary>영상 제작 과정과 학교 업무 도우미 시연 보기</summary>

#### 관광 홍보 영상　·　AI-이음

대본에 쓰인 출처와 AI 표시를 확인하고 담당자가 영상을 검토합니다. 서비스 코드는 비공개입니다.

<img src="ieum-flow.gif" width="660" alt="장소를 고르고 대본을 검토한 뒤 홍보 영상을 만들어 내려받는 네 단계">

#### 학교 AI 업무 도우미　·　단독 개발·운영

교사 12명을 위한 업무별 안내 사이트를 기획·개발하고 교원 연수 2회를 진행했습니다. 16개 페이지의 글자 크기를 점검해 14px 미만인 곳을 **435곳에서 39곳**으로 줄였습니다.

<img src="noan-demo.gif" width="660" alt="학교 업무를 선택하면 단계별 안내와 복사할 수 있는 예문이 나타나는 화면">

</details>

## 더 살펴볼 프로젝트

- [감염병 조기경보 실험](https://github.com/zln02/urban-immune-system)　17개 지역의 생활 데이터로 만든 신호를 실제 신고 자료와 대조했습니다.
- [ThinQ Workspace Sentinel](https://github.com/zln02/thinq-workspace-sentinel)　실내 센서 값에 따라 공기청정기가 작동하고 원래 상태로 돌아오는 과정을 시연했습니다.
- [Quant Agent](https://github.com/zln02/quant-agent)　자동매매 시스템을 4개월 운영하며 외부 서비스 장애에 대응한 과정을 기록했습니다. 운영은 종료했습니다.

## 기술을 적용한 곳

| 분야 | 주요 도구와 경험 |
| --- | --- |
| 서비스 개발 | Python · FastAPI · PostgreSQL로 API와 데이터 흐름 설계 |
| AI와 데이터 | Claude API · OpenAI API · RAG · SBERT · pandas · XGBoost로 검색과 예측을 시험하고 결과 비교 |
| 배포와 운영 | Docker · nginx · AWS · GCP로 배포하고 사용량과 장애 감시 |
| 개발 자동화 | Claude Code · Codex CLI · MCP로 반복 작업과 결과 점검 연결 |

## 교육과 수상

신입 개발자 · 컴퓨터공학 전공 · 중학교 AI교육 코디네이터(2026.09–)  
LG전자 DX School 5기 수료(992시간) · 정보처리기사 필기 합격

- **2026.09**　K-디지털 트레이닝 해커톤 아이디어상 · 곁눈
- **2026.06**　LG전자 DX School DX 프로젝트 장려상 · ThinQ Workspace Sentinel
- **2026.03**　LG전자 DX School CX 프로젝트 최우수상
- **2026.03**　한국능률협회 데이터로 미래를 그리는 AI 아이디어 공모전 **대상** · 감염병 조기경보 실험
