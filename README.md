<a href="https://zln02.github.io/"><img src="assets/cover.png" width="100%" alt="박진영 · AI 서비스 풀스택 개발자 · Python, FastAPI, SQL, JavaScript"></a>

**AI 서비스 풀스택 개발자입니다.** 학생이 그린 그림을 영상으로 만드는 웹 도구를 개발했습니다. 그림을 고르는 화면부터 외부 AI에 생성을 요청하고 결과를 저장하는 과정까지 연결했습니다.

[**포트폴리오**](https://zln02.github.io/)　·　[AI 미술·행사 게임 시연](https://zln02.github.io/#s7)　·　[구현 코드 모아 보기](https://zln02.github.io/#s12)　·　[연락하기](https://zln02.github.io/#s13)

## 미술 수업에서 그림을 영상으로 바꾸는 도구

미술 수업 6차시 동안 생성 요청 157건 중 152건이 완료됐습니다. 이미지 83건과 영상 69건이 저장됐고 집계 당시 이미지 3건은 대기, 2건은 실패였습니다. 같은 그림으로 다시 요청한 작업도 각각 셌습니다.

[**교사 시험용 그림과 5초 영상 비교 →**](https://zln02.github.io/#art)　·　[수업 기록과 검증 범위](https://zln02.github.io/#s7)

## 설문 보고서의 수치 검사 · 교사 스튜디오

수업 자료를 만드는 도구 8개를 단독 개발했습니다. 그중 보고서 도구는 Python으로 항목별 평균을 다시 계산합니다. 합성 설문으로 만든 보고서에서 그래프와 요약문의 값을 따로 바꾸자 두 오류를 각각 찾아냈습니다.

[**보고서 숫자 바꿔 보기 →**](https://zln02.github.io/#report)　·　[검사 테스트](https://github.com/zln02/teacher-studio/blob/main/tools/test_report_integrity.py#L64-L102)　·　[수업 자료 시연](https://zln02.github.io/#s5)　·　[일괄 평가 코드](https://github.com/zln02/teacher-studio/blob/main/docs/research/ceiling-eval-2026-11/raw/orch.py#L329-L448)

## 개발 기록

| 프로젝트 | 직접 맡은 일과 확인할 수 있는 결과 |
| --- | --- |
| [행사 퀴즈 출제와 진행](https://zln02.github.io/#s8) | 교사가 문항과 제한 시간을 바꾸는 화면을 만들었습니다. 저장한 문제가 출제 화면에 그대로 나오는지 가상 참가자로 시험했습니다. |
| [의심 문자 확인 · 곁눈](https://zln02.github.io/#s6) | 6인 팀에서 FastAPI 서버와 데이터베이스 설계, 배포와 평가를 맡았습니다. 후속 실험에서 요청이 나뉘면 경고가 늦어지는 조건을 재현했습니다. [경고 실험](https://zln02.github.io/#replay) · [Python과 SQLite](https://github.com/zln02/gyeotnun/tree/main/api/quality_replay) |
| [관광 홍보 영상 제작 · AI-이음](https://zln02.github.io/#s10) | 3인 팀에서 대본 승인부터 영상 제작까지 서버에서 연결하고 운영과 결과 분석을 맡았습니다. 11월 현장 시험에서 9명 중 8명이 영상을 완성했습니다. [팀의 영상 예시와 제작 과정](https://zln02.github.io/#s11) |

곁눈의 앱 화면·검색·글자 인식·개인정보 가리기·AI 지시문은 팀원이 담당했습니다. 곁눈 서버 운영은 종료했습니다. [연락처 변경 감지 실험](https://github.com/zln02/gyeotnun-engine)은 팀 개발을 마친 뒤 별도로 진행했습니다. AI-이음의 서버 코드는 비공개입니다.

<sub>보고서 검사 테스트와 경고 재현은 2026년 12월에 Codex와 함께 합성 데이터로 진행했습니다. [두 예시 다시 계산하기](https://github.com/zln02/zln02.github.io#로컬-검증)</sub>
