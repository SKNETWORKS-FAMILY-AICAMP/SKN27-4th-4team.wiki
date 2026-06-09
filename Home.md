# SKN27-4th-4team Wiki

## 1. 프로젝트 wiki

이 Wiki는 프로젝트의 기획 내용, 요구사항 정의, 화면 설계, **기능 구현 상세**, **브랜치 이슈 관리**를 정리하기 위한 문서 공간이다.

프로젝트의 상세 작업 내역은 GitHub Issue, Pull Request, Commit History와 연결하여 관리한다.

---

## 2. 기획 문서

| 문서 | 설명 | 연결 이슈 |
|---|---|---|
| [[01_프로젝트_개요]] | 프로젝트 목적, 서비스 방향, 핵심 기능 범위 정리 | [#23 프로젝트 초안 / 방향 설정](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/23) |
| [[02_기획_정리]] | 요구사항 정의서와 화면 설계서 작성을 위한 상위 기획 정리 | [#23 프로젝트 초안 / 방향 설정](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/23) |
| [[03_요구사항_정의]] | 기능 요구사항, 비기능 요구사항, 기능별 구현 기준 정리 | [#24 요구사항 정의서](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/24) |
| [[04_화면_설계]] | 주요 화면 구성, 사용자 흐름, 화면별 기능 연결 정리 | [#25 화면 설계서](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/25) |

---

## 3. 개발 문서

| 문서 | 설명 |
|---|---|
| [[05_기능_구현_상세]] | 기능별 처리 흐름(이슈·task), 코드·API 구현 상세 |
| [[06_브랜치_이슈_관리]] | feature 브랜치 이슈·task·PR 인덱스 (→ 05 링크) |
| [[07_PR_커밋_히스토리]] | PR과 커밋 흐름을 기준으로 개발 히스토리 정리 |
| [[08_데이터_및_파이프라인]] | 데이터 적재, 파이프라인, 검색/RAG/GraphDB 기반 데이터 흐름 정리 |
| [[09_시스템_아키텍처]] | 프론트엔드, 백엔드, 데이터베이스, 모델 호출 구조 정리 |

---

## 4. 개발 브랜치 이슈

feature 브랜치 단위로 실제 개발 작업을 추적한다.

| 브랜치 / 작업 단위 | 설명 | 연결 이슈 |
|---|---|---|
| [`feature_route`](06_브랜치_이슈_관리#feature-route) | 라우팅 관련 기능 작업 | [#26 feature_route](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/26) |
| [`feature_routine_setting`](06_브랜치_이슈_관리#feature-routine-setting) | 루틴 설정 기능 작업 | [#27 feature_routine_setting](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/27) |
| [`feature_pcj_rag`](06_브랜치_이슈_관리#feature-pcj-rag) | RAG 및 검색 로직 관련 작업 | [#28 feature_pcj_rag](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/28) |
| [`feature_yunjung_routine_recommend`](06_브랜치_이슈_관리#feature-routine-recommend) | 루틴 추천 기능 작업 | [#29 feature_yunjung_routine_recommend](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/29) |
| [`feature_yunjung_routine_recommendation_final`](06_브랜치_이슈_관리#feature-routine-recommend-final) | 루틴 추천 최종 정리 작업 | [#30 feature_yunjung_routine_recommendation_final](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/30) |
| [`feature_exercise`](06_브랜치_이슈_관리#feature-exercise) | 운동 관련 기능 작업 | [#31 feature_exercise](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/31) |
| [`feature-kyeongsu-authentication`](06_브랜치_이슈_관리#feature-authentication) | 인증, 회원가입, 로그인, 사용자 검증, 관련 UI/UX 작업 | [#32 feature-kyeongsu-authentication](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/32) |
| [`feature_pilljoo_graphdb`](06_브랜치_이슈_관리#feature-graphdb) | GraphDB 관련 기능 작업 | [#33 feature_pilljoo_graphdb](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/33) |

---

## 5. 개발 카테고리 이슈

개발 카테고리에서는 feature 브랜치 단위 작업 이슈만 추적한다.

- [#26 feature_route](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/26)
- [#27 feature_routine_setting](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/27)
- [#28 feature_pcj_rag](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/28)
- [#29 feature_yunjung_routine_recommend](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/29)
- [#30 feature_yunjung_routine_recommendation_final](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/30)
- [#31 feature_exercise](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/31)
- [#32 feature-kyeongsu-authentication](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/32)
- [#33 feature_pilljoo_graphdb](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues/33)

---

## 6. GitHub 저장소 링크

- [Repository](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team)
- [Issues](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/issues)
- [Pull Requests](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/pulls)
- [Commit History](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN27-4th-4team/commits/dev)