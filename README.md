# 안녕하세요, 백엔드 개발자 김지오입니다

**도메인을 먼저 이해하고, 당연한 것도 다시 따져 보는 백엔드 개발자**<br>
📮 sjgio0515@gmail.com

기술을 고르기 전에 <b>"이 서비스에서 무엇이 지켜져야 하는가"</b>부터 정의합니다.

- 팝업 예약 대기열에서는 **먼저 온 사람이 먼저 예약 기회를 얻어야 한다**고 보고, Redis에 장애가 나도 순서가 뒤바뀌지 않도록 설계했습니다.

당연해 보이는 것도 <b>다시 따져 봅니다</b>.

- 모의투자 서비스에서는 캐시라면 Redis라는 의견이 먼저 나왔습니다. 하지만 시세는 오래 남아 있는 값보다 **신선한 값**이 중요하다고 보고, 애플리케이션 메모리에 최신 시세만 두기로 팀과 합의했습니다.
- 팝업 예약 대기열에서는 대기 중에 나간 사람을 꼭 찾아내 지워야 한다고 생각했습니다. 멘토 피드백을 받고 도메인을 다시 보니 그대로 두어도 예약 순서와 재고에는 영향이 없어, 찾아내는 과정을 없애고 대기열 TTL 설계를 **단순하게** 바꿨습니다.

외우기보다 <b>제 방식으로 이해해 보고 맞는지 확인하는</b> 공부를 학부 때부터 해 왔고, 그렇게 성적장학금을 7회 받고 학과 수석으로 졸업했습니다.<br>서비스의 도메인을 제대로 배워, 맡은 기능이 서비스 전체에서 어떤 의미인지 함께 보며 일합니다.

## 💻 PROJECTS

### [PopSpot](https://github.com/prgrms-be-devcourse/NBE9-11-final-Team07) · 팝업스토어 예약 서비스

`2026.06 ~ 2026.07` 5인 팀 팀장 · **대기열과 장애 복구 담당**

> **지켜야 할 것** · 먼저 온 사람의 예약 우선권

#### 판단과 이유

1. **순번의 정본은 DB에 두고, Redis ZSET은 조회에 사용**<br>
   순번은 곧 예약 우선권이라, Redis 데이터가 유실돼도 순서를 복원할 수 있어야 함

2. **Circuit Breaker와 별개로, 대기열 재구축이 끝날 때까지 신규 등록 차단**<br>
   Redis가 다시 응답해도 대기열은 아직 비어 있음. 그사이 등록을 받으면 늦게 온 사람이 앞 순번을 받게 됨

3. **대기 중 생존 추적을 없애고, 입장 이후에만 TTL 부여**<br>
   입장할 때 주는 것은 좌석이 아닌 예약 페이지 진입 권한이라, 이탈자가 남아 있어도 재고를 막지 않음

순번 저장 방식과 TTL은 피드백을 받고 다시 설계한 부분입니다.

#### 부하 테스트

| 항목 | 대기열 없이 | 대기열 적용 |
|:--|--:|--:|
| 예약 API p95 | 2.63s | **250ms** |
| DB 커넥션 획득 시간 (피크) | 1.11s | **505ms** |

<details>
<summary>측정 조건과 테스트 코드</summary>

- k6로 500명이 순간적으로 몰리는 상황(1초 만에 0 → 600 req/s)을 재현
- 로컬 환경에서 커넥션 경합이 드러나도록 DB 커넥션 풀을 3개로 제한
- [테스트 코드](https://github.com/prgrms-be-devcourse/NBE9-11-final-Team07/blob/develop/k6/h4-baseline-vs-gated.js)

</details>

<br>

### [주식두개더](https://github.com/prgrms-be-devcourse/NBE9-11-2-Team02) · 모의투자 서비스

`2026.04 ~ 2026.05` 6인 팀 팀장 · **실시간 시세와 차트 담당**

> **지켜야 할 것** · 시세의 신선도, 그리고 초당 1건인 외부 API 호출 한도

#### 판단과 이유

1. **시세 수집을 REST 순회 조회에서 WebSocket 구독으로 전환**<br>
   20개 종목을 초당 1건씩 조회하느라 한도를 다 써서 차트 호출까지 실패. 전환 후 종목당 갱신 20초 → 화면 반영 1.5초 이내

2. **실시간 시세는 Redis 대신 애플리케이션 메모리에 저장**<br>
   시세는 남아 있는 값보다 신선한 값이 중요하고, 단일 인스턴스로 충분한 규모

3. **차트는 Caffeine에 캐시하고, 장 마감(15:30)에 초기화**<br>
   TTL만으로는 장 마감 후 확정된 당일 봉이 반영되지 않음

#### 부하 테스트

| 항목 | 캐시 OFF | 캐시 ON |
|:--|--:|--:|
| 외부 API 호출 (Stub) | 22,177회 | **41회** |
| 차트 조회 p95 | 540ms | **69ms** |

<details>
<summary>측정 조건과 테스트 코드</summary>

- k6로 최대 50명이 11분간 차트를 조회
- 실제 API는 호출 한도 때문에 부하를 줄 수 없어 200±50ms 지연 Stub으로 대체
- [테스트 코드 (Kotlin 전환 버전)](https://github.com/prgrms-be-devcourse/NBE9-11-3-Team02/tree/dev/k6/chart)

</details>

#### 팀 운영

- WebSocket을 다뤄 본 팀원이 없어 주제를 바꿔야 할 수도 있다고 보고, 본격 개발 전에 외부 API 연결과 시세 수신을 직접 검증해 착수 2~3일 차에 주제 확정
- 작업 규모를 추정해 핵심 기능부터 일정을 잡고, 팀 진척에 맞춰 완급을 조절해 2주 안에 완성 (피어리뷰 협업 4.8/5)

<br>

### [동구라미](https://github.com/USW-Circle-Link/USW-Circle-Link-Server) · 수원대학교 중앙동아리 통합 관리 서비스

12인 팀 · PM 겸 백엔드 팀장 · **실사용자 대상 배포와 운영**

중앙동아리 회장과 동아리원으로 각각 겪은 운영 불편을 바탕으로 기획했습니다.

#### 직접 구현한 기능

- 지원자 합격 처리와 결과 푸시 알림 (FCM)
- 동아리원 명단 엑셀 업로드·다운로드
- 사진 업로드 (AWS S3)

[작성한 커밋](https://github.com/USW-Circle-Link/USW-Circle-Link-Server/commits/main/?author=zioJioh)

<br>

## 🔨 SKILLS

| 분류 | 기술 |
|:--|:--|
| **Language** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) |
| **Backend** | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white) ![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white) |
| **Database** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) |
| **Test & Monitoring** | ![JUnit](https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white) ![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) |
| **Infra & DevOps** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |


## 🎓 EDUCATION

| 과정 | 기간 | 비고 |
|:--|:-:|:-:|
| 수원대학교 정보보호학과 학사 | 2020.03 ~ 2026.02 | **학과 수석 졸업** |
| 프로그래머스 백엔드 엔지니어링 데브코스 9기 | 2026.01 ~ 2026.07 | 848시간 |

## ✨ EXPERIENCES

| 활동 | 기간 |
|:--|:-:|
| FLAG 개발동아리 (2024년 회장) | 2023.09 ~ 2025.12 |
| 2025 학생 창업유망팀 300+ **선정** · 섬세 (4인 팀, 백엔드 단독 담당)<br>고객의 세부 요구사항을 디자이너가 미리 확인할 수 있는 헤어 예약 서비스 | 2025.06 ~ 2025.09 |
| 프로보노 ICT멘토링 · [편안시선](https://github.com/feel-the-aisle/Backend) (4인 팀 팀장)<br>시각장애인이 편의점에서 길과 상품을 찾도록 진동과 음성으로 안내하는 서비스 | 2024.05 ~ 2024.11 |
| KCI 논문 게재 (**제1저자**)<br>[Spring Security와 Apache Shiro의 CSRF 공격 방어 기법 비교 분석 및 검증](https://doi.org/10.33778/kcsa.2024.24.2.079) | 2024.06 |

## 🏅 AWARD & CERTIFICATE

| 내용 | 주관 | 시기 |
|:--|:-:|:-:|
| ICT 해커톤 **대상** · [수워나이](https://github.com/2025-sw-hackathon/backend) (6인 팀 팀장)<br>수원대학교 홈페이지의 정보 접근을 개선한 서비스 | 수원대학교 | 2025.05 |
| 정보처리기사 | 한국산업인력공단 | 2025.09 |
