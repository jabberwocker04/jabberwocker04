# Jabberwocker | 백엔드 개발 · 시스템 운영

반도체 FAB 위치 추적과 통신 시스템을 운영하며 장애를 분석하고 복구해 왔습니다. 개인·팀 프로젝트에서는 Java·Spring Boot로 API와 서비스를 구현하고, Claude Code와 Codex를 설계·개발·검증에 활용합니다.

## 대표 프로젝트

### 1. [Git & Run](https://github.com/jabberwocker04/gitandrun) · 배달 주문 플랫폼
- **담당:** 메뉴 CRUD 개발. 팀 서비스에 Gemini를 연동해 메뉴 설명 생성을 지원했습니다.
- **구성:** Spring Boot · QueryDSL · Gemini API · AWS EC2/RDS

### 2. [Sparta Logistics](https://github.com/jabberwocker04/ch2-sparta-logistics) · 물류·배송 MSA
- **담당:** API Gateway, 사용자 도메인, Slack 연동. Gateway에서 JWT 인증을 처리하는 구조를 구현했습니다.
- **구성:** Spring Boot · Spring Cloud Gateway · OpenFeign

### 3. [BoardCrud](https://github.com/jabberwocker04/BoardCrud) · 개인 게시판
- Spring Boot와 MySQL로 만든 게시판입니다. Spring Data JPA와 Thymeleaf를 사용해 화면부터 데이터 저장까지 연결했습니다.

**그 외 팀 작업:** [BOBJOOL](https://github.com/BobJool/Waiting-Reservation-Service/wiki)에서는 식당 예약·웨이팅 서비스의 레스토랑 CRUD·검색·운영 시간 도메인을 맡았습니다. Redis/Redisson 분산 락과 JMeter 부하 테스트도 팀 프로젝트에서 경험했습니다.

## AI와 함께 만드는 개인 프로젝트

- **원격 개발:** Android에서 PC의 Claude Code 세션을 제어하는 브리지 도구를 만들었습니다. (소스 비공개)
- **공공데이터 활용:** 정부 지원사업 공고를 모으고 사용자 조건과 매칭해 추천 이유를 설명하는 도구를 개발 중입니다. (소스 비공개)
- **백테스트·모의매매:** Python으로 전략을 실험하고 결과를 검증합니다. 공개 예제인 [VibeCodingPractice](https://github.com/jabberwocker04/VibeCodingPractice)는 모의매매·Telegram 알림과 제어까지 구현한 프로토타입입니다.

## 경력

| 회사 | 역할 | 내용 |
|------|------|------|
| **이시스랩** | SK hynix MAPS 운영 엔지니어 | SK hynix 반도체 FAB 위치 측위 시스템 MAPS 운영, 장애 분석 및 복구 |
| **수데이타** | SKT PCRF/NSSF 운영 | SKT 모바일 데이터 트래픽 제어 시스템 PCRF/NSSF 운영, 테스트/배포/장애 대응 |
| **프리랜서** | 유지보수 | 현대오토에버 C++/MFC 기반 지도 구축툴 유지보수 |

---

## 연락처

📧 jkh_0216@naver.com &nbsp;&nbsp; 📱 010-3238-2607

## 기술

- **백엔드:** Java · Spring Boot · Spring Security · Spring Data JPA · QueryDSL
- **서비스 연동·운영:** Spring Cloud · Kafka · Redis · Docker · AWS · Prometheus · Grafana · JMeter
- **데이터·프로토타이핑:** MySQL · PostgreSQL · Python · FastAPI · Next.js
