<a href="https://zln02.github.io/"><img src="assets/cover.png" width="100%" alt="박진영 · AI 서비스 풀스택 개발자 · Python, FastAPI, SQL, JavaScript"></a>

교사를 위한 업무 도구와 AI 서비스의 서버를 만듭니다. 보고서의 숫자가 원자료와 맞는지, 서버가 정상 응답해도 AI가 제 역할을 하는지 검사합니다.

[**포트폴리오**](https://zln02.github.io/)　·　[구현 코드 모아 보기](https://zln02.github.io/#s12)　·　[연락하기](https://zln02.github.io/#s13)

## 대표 작업　·　교사 스튜디오

**설문 보고서에서 다른 항목의 점수가 섞인 곳을 찾습니다.** 수업 자료를 만드는 도구 8개를 단독 개발했습니다. 자료 분석 도구에서는 Python으로 항목별 평균을 다시 계산해 그래프와 요약문을 대조합니다.

[**보고서 숫자 바꿔 보기 →**](https://zln02.github.io/#report)　·　[검사 테스트](https://github.com/zln02/teacher-studio/blob/main/tools/test_report_integrity.py#L64-L102)　·　[수업 자료 시연](https://zln02.github.io/#s5)　·　[일괄 평가 코드](https://github.com/zln02/teacher-studio/blob/main/docs/research/ceiling-eval-2026-11/raw/orch.py#L329-L448)

## 개발 기록

| 프로젝트 | 직접 맡은 일과 확인할 수 있는 결과 |
| --- | --- |
| [학교 업무 안내](https://zln02.github.io/#s8) | 단독 기획·개발·운영. 교사가 도구 이름을 몰라도 업무를 검색해 예문을 찾도록 했습니다. [JavaScript 검색 코드](https://github.com/zln02/noan-ai/blob/main/guide/home-alpine.js#L159-L174) |
| [곁눈](https://zln02.github.io/#s6) | 6인 팀에서 FastAPI 서버와 데이터베이스 설계, 배포와 평가를 맡았습니다. 후속 실험에서 요청이 나뉘면 경고가 늦어지는 조건을 재현했습니다. [경고 실험](https://zln02.github.io/#replay) · [Python과 SQLite](https://github.com/zln02/gyeotnun/tree/main/api/quality_replay) |
| [AI-이음](https://zln02.github.io/#s10) | 3인 팀에서 대본 승인부터 영상 제작까지 서버에서 연결하고 운영과 결과 분석을 맡았습니다. 11월 현장 시험에서 9명 중 8명이 영상을 완성했습니다. [제작 과정](https://zln02.github.io/#s11) · [Verivid 영상 2편과 실험 결과](https://zln02.github.io/verivid-portfolio/) |

곁눈의 앱 화면·검색·글자 인식·개인정보 가리기·AI 지시문은 팀원이 담당했습니다. 서버 운영은 종료했고 AI-이음의 서버 코드는 비공개입니다.

<sub>보고서 검사 테스트와 경고 재현은 2026년 12월에 Codex와 함께 합성 데이터로 진행했습니다. [두 예시 다시 계산하기](https://github.com/zln02/zln02.github.io#로컬-검증)</sub>
