# 조성우 · Backend Developer

**장애가 나도 돈이 맞는 시스템을 만드는 Java · Spring 백엔드 개발자입니다.**

두 개의 금융 도메인 팀 프로젝트에서 정산 배치, 원장 대사, 동시성 제어, 대외계 연동을 직접 설계하고 구현했습니다.            
락, UNIQUE, DB 권한 같은 보호 장치는 하나씩 빼 보는 테스트로 실제로 돈을 지키는지 확인합니다.

Email: jsw1513a@naver.com

| 은행 무응답 시 | 월 마감 재실행 시 | 동시 출금 시 | 보호 장치 제거 시 |
|:---:|:---:|:---:|:---:|
| **이체 1회** | **중복 배부 0건** | **대사 차이 0원** | **테스트 전부 실패** |

<br>

## 대표 프로젝트

### 1. 법인카드 정산 · 지급 시스템

카드 사용 내역을 전표 → 월 마감 → 대사 → 대금 이체까지 처리하는 정산 시스템 (카드사 · 은행 · ERP는 모의 서버)

`2026.11 ~ 2026.12 (3주)` `4명 · 팀장 · 백엔드` `한경닷컴 IT교육센터` &nbsp;[Repository](https://github.com/card-settlement-team/corporate-card-settlement)

**기술** &nbsp;Java 17 · Spring Boot 3.5 · Spring Batch · MyBatis · Oracle 23 · Flyway · JUnit 5 · Testcontainers · Mockito · MockMvc

#### 담당 업무

| 영역 | 내용 |
|---|---|
| 원장 · 전표 | 카드 내역 수신, 결의 승인 · 전표 생성, 예산 통제 |
| 마감 · 대사 | Spring Batch 월 마감 · 부서 배부, 카드사 청구 대사, 은행 이체 대사 |
| 대외계 | 카드 대금 이체, 응답 불명 시 재조회, ERP 전송 재시도 |
| 공통 기반 | 오류 응답 형식, 거래추적번호, 멱등 처리, DB 계정 분리 |
| 팀장 | 일정 관리, 산출물 10종 작성, develop 보호 · 교차 리뷰 운영 |

팀 PR 60개 중 25개 작성 · 팀원 담당: 로그인 · 권한, 화면, 모의 서버, 배포

#### 핵심 설계 · 트러블슈팅

**은행 무응답 시 이중 이체** · [코드](https://github.com/card-settlement-team/corporate-card-settlement/blob/5dfd49d64e95d7f0dccbb3fff4e312e7ea919b55/backend/src/main/java/com/cardsettlement/transfer/service/TransferProcessingService.java#L52-L92)
- 문제: 시간 초과를 실패로 보고 새로 보내면 100만 원이 200만 원 출금 (테스트로 재현)
- 해결: 무응답은 '처리 중'으로 두고 같은 이체번호(멱등키)로 재조회, 은행 호출은 승인 커밋 뒤 트랜잭션 밖에서
- 결과: 은행 무응답에도 이체 1회

**월 마감 재실행 시 중복 배부** · [코드](https://github.com/card-settlement-team/corporate-card-settlement/blob/5dfd49d64e95d7f0dccbb3fff4e312e7ea919b55/backend/src/main/java/com/cardsettlement/closing/batch/AllocationWriter.java#L37-L74)
- 문제: 배치를 다시 돌리면 같은 전표가 두 번 배부될 위험
- 해결: 처리 위치와 배부 결과를 같은 커밋에 기록, (마감월, 전표, 부서) UNIQUE
- 결과: 같은 달을 다시 돌려도 배부 1회

**반대 방향 예산 이동의 상호 대기** · [코드](https://github.com/card-settlement-team/corporate-card-settlement/blob/5dfd49d64e95d7f0dccbb3fff4e312e7ea919b55/backend/src/main/java/com/cardsettlement/budget/service/BudgetTransferService.java#L77-L90)
- 문제: A→B, B→A 동시 50건이 서로의 행을 잡고 기다리다 락 대기 초과로 실패
- 해결: 이동 방향과 관계없이 부서 코드 오름차순으로 잠그고, 잔액 검사는 잠근 뒤에
- 결과: 50건 모두 성공, 잔액 합계 유지

<details>
<summary><b>검증 방법 더 보기</b></summary>
<br>

- 보호 장치 8종(UNIQUE, 행 잠금, DB 권한 등)을 하나씩 빼면 모두 테스트 실패
- Testcontainers로 모의 카드사 · 은행 · ERP 서버를 띄워 장애를 넣는 대외계 증명 테스트 12개
- 앱 DB 계정으로는 원장 · 이력 테이블 10개 수정 · 삭제 불가 (ORA-41900)
- 전표 10만 건 월 마감 436.8초 (개발자 PC 측정 참고값)

</details>

<br>

### 2. StockShield

모의 주식 거래에서 계좌 도용을 막고 원장 잔고를 매일 대사하는 증권 시스템 (한국투자증권 실시간 시세 연동)

`2026.10 ~ 2026.11 (3주)` `3명 · 팀장 · 백엔드` `한경닷컴 IT교육센터` &nbsp;[Repository](https://github.com/stockshield/stockshield)

**기술** &nbsp;Java 17 · Spring Boot 3.3 · Spring Data JPA · Spring Security · JWT · Spring Mail · PostgreSQL 15 · Redis · Flyway · JUnit 5 · Testcontainers · k6

#### 담당 업무

| 영역 | 내용 |
|---|---|
| 원장 | 주문 · 출금을 계좌 행 락과 멱등키로 한 트랜잭션 처리, 거절 결과도 저장 |
| 원장 대사 | 평일 16:00 정기 대사, 관리자 실행 API, 불일치 시 관제 경보 |
| 회원 · 인증 | JWT 로그인, 새 기기 이메일 인증, 출금 비밀번호, 관리자 API |
| 검증 | 쿼리테스트 24항목, 동시성 · 멱등 통합 테스트, k6 부하 테스트 |
| 팀장 | 일정 · 문서 관리, 산출물 13종 작성, 원장-FDS 연결 합의서로 담당 경계 확정 |

백엔드 API 31개 중 23개 구현 · 팀원 담당: 시세 수집, FDS 판단, AI 서버, 화면, 배포

#### 핵심 설계 · 트러블슈팅

**동시 출금 시 잔고 덮어쓰기** · [PR #17](https://github.com/stockshield/stockshield/pull/17)
- 문제: 같은 계좌에 300만 원 출금 2건을 동시에 넣자 기록은 2건, 잔고는 한 번만 차감
- 해결: 계좌 행 하나만 잠그고 멱등키 · 24시간 누적액 확인과 차감을 한 커밋으로 처리
- 결과: 대사 차이 0원 (락을 빼면 동시성 테스트 8개 중 7개 실패)

**계좌 락이 대사 결과 저장까지 막음** · [PR #18](https://github.com/stockshield/stockshield/pull/18)
- 문제: `FOR UPDATE`가 외래 키 확인 락과 충돌해, 계좌를 참조하는 행 저장이 2초 대기 후 실패
- 해결: 키를 바꾸지 않는 갱신이라 `FOR NO KEY UPDATE`로 변경
- 결과: 2,002.6ms 대기 후 실패 → 4.6ms에 저장

**업무 거절까지 롤백되는 문제** · [PR #17](https://github.com/stockshield/stockshield/pull/17)
- 문제: 거절을 예외로 롤백하면 비밀번호 오류 횟수도 사라져 '5회 오류 시 계좌 잠금'이 동작하지 않음
- 해결: 업무 거절은 결과로 커밋하고, 시스템 오류만 전체 롤백
- 결과: 오류 횟수 누적과 계좌 잠금 정상 동작

<details>
<summary><b>검증 방법 더 보기</b></summary>
<br>

- 계좌 락 등 보호 장치 10종을 하나씩 빼면 모두 테스트 실패
- 장 마감 대사: REPEATABLE READ 스냅샷에서 거래 내역으로 잔고를 다시 계산해 비교, 배포 서버 정기 대사 불일치 0건 ([PR #18](https://github.com/stockshield/stockshield/pull/18))
- 쿼리테스트 24항목 실행, 판정 21항목 모두 통과
- k6 동시 50명 (로컬 PC): 주문 p95 93.7ms, 출금 p95 47.6ms, 실패 · 불일치 0건

</details>

<br>

## 개발 방식

- 구현 전에 요구사항 명세서, API · 인터페이스 정의서, ERD를 먼저 확정
- 돈이 움직이는 PR은 리뷰 승인 뒤에만 merge (develop 보호, CODEOWNERS로 리뷰 담당 지정)
- Claude Code로 구현 속도를 높이고, 보호 장치를 하나씩 뺀 테스트로 직접 검증

<br>

## 그 밖의 프로젝트

| 프로젝트 | 인원 · 역할 | 기술 | 담당 |
|---|---|---|---|
| [V-MAP](https://github.com/developer00015/v-map) (2026)<br>MRI 가상 조영 | 6명<br>QA · 백엔드 | Python<br>Flask | MRI 약 100장 일괄 추론 API, QA 문서 8종 |
| [TIX](https://github.com/developer00015/tix) (2025)<br>MRI 위변조 판별 | 6명<br>PM · 백엔드 | Python<br>Flask | 위조 판정 API, 판정 기준을 서버 한 곳에서 관리 |
| [Pill Care](https://github.com/developer00015/pill-care) (2025)<br>복약 관리 앱 | 7명<br>PM · 데이터 처리 | Java<br>Android | 처방 엑셀 파싱, 복약 알람, 위험 성분 3단계 검사 |
| [Fall Catcher](https://github.com/developer00015/fall-catcher) (2024)<br>병원 낙상 모니터링 | 2명<br>팀장 · DB | C#<br>Firebase | 관리자 PC 프로그램, 경고 상태 규칙 설계, 성과전시회 우수상 |
| [Food Miner](https://github.com/developer00015/food-miner) (2024)<br>소비기한 관리 앱 | 5명<br>PM · DB | C#<br>Firebase | 메모 기능, 세 화면의 저장 규칙 통일 |
| [거북목 교정기](https://github.com/developer00015/turtleneck) (2024)<br>자세 교정 웨어러블 | 3명<br>팀장 · DB | C#<br>Firebase | 날짜별 기록 구조 설계, PC 조회 |
| [3D 메시 결합 연구](https://github.com/developer00015/3d-human-synthesis) (2025~2026)<br>MITBD Lab | 2명<br>학부연구생 | Python | 결합 방법 5종 비교(3종 직접 구현), 제1저자 논문 |

<br>

## 기술 스택

**프로젝트에서 직접 개발 · 적용**

| 분류 | 기술 |
|---|---|
| Language | Java, SQL |
| Backend | Spring Boot, Spring Batch, MyBatis, Spring Data JPA, Spring Security · JWT |
| Database | Oracle, PostgreSQL, Redis, Flyway |
| Test | JUnit 5, Testcontainers, Mockito, MockMvc, k6 |

**사용 경험 (학부 프로젝트 · 교육 실습)**

Python · Flask, C#, JavaScript · React, Docker, GitHub Actions, AWS EC2, Naver Cloud, Tomcat, Linux

<br>

## 학력 · 교육

| 기간 | 내용 |
|---|---|
| 2021.03~2027.02 | **건양대학교 의료IT공학과** (컴퓨터공학심화) 졸업예정 · 학점 4.12 / 4.5 |
| 2026.06~2026.12 | **AI와 자바(Spring) 풀스택 과정** 952시간 · 한경닷컴 IT교육센터 |
| 2026.02~2026.08 | 생성형 AI API 활용 입문 · 심화 45시간 · 건양대학교 SW중심대학사업단 |
| 2026.02~2026.06 | DevOps & CI/CD 자동화 입문 · 심화 45시간 · 건양대학교 SW중심대학사업단 |
| 2026.02~2026.06 | 멀티클라우드 솔루션 아키텍트 입문 21시간 · 건양대학교 SW중심대학사업단 |
| 2026.04 | Agentic AI 트렌드와 AI 개발 도구 활용 실습 28시간 · 건양대학교 SW중심대학사업단 |
| 2025.12 | 네이버클라우드 아카데미 3기 Literacy 과정 40시간 · 네이버클라우드 |

## 자격증

| 취득일 | 자격증 |
|---|---|
| 2026.12 | **정보처리기사** (한국산업인력공단) |
| 2026.06 | **SQLD** (한국데이터산업진흥원) |
| 2026.01 | NAVER Cloud Platform Certified Associate (네이버클라우드) |
| 2026.02 | Azure AI Fundamentals, AI-900 (Microsoft) |
| 2026.02 | 빅데이터실무활용능력 1급 (한국미래인재능력개발원) |
| 2026.07 | 직무능력 인증서: 멀티 클라우드 기반 DevOps & CI/CD 엔지니어 심화 (국가평생교육진흥원) |
| 2026.09 | 직무능력 인증서: 생성형 AI API 활용 전문가 심화 (국가평생교육진흥원) |

## 수상

| 수상일 | 수상 |
|---|---|
| 2026.05 | 우수 포스터상 (대한의용생체공학회 춘계학술대회) |
| 2024.12 | 설계교과목 성과전시회 우수상, Fall Catcher (건양대학교 공학교육혁신센터) |

## 논문

| 발표일 | 논문 |
|---|---|
| 2026.07 | 실시간 병동 낙상 감지 및 통합 모니터링 시스템 연구<br>제1저자 · 한국지식정보기술학회 하계학술대회 |
| 2026.05 | PCA 기반 이종 3D Mesh 통합을 위한 위상 봉합과 하모닉 페어링 기법의 비교 분석<br>제1저자 · 대한의용생체공학회 춘계학술대회 |
| 2026.05 | 단일 이미지 기반 DECA–SMPL-X 통합에서 파라미터 통합과 디테일 전이 비교 분석<br>제2저자 · 대한의용생체공학회 춘계학술대회 · 우수 포스터상 |
