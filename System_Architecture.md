# System Architecture

## ENG

## KOR

### 1. 요구 사항 분석

**기능적 요구 사항**

- 사용자 등록 및 로그인 기능
- 일정 생성, 수정, 삭제 기능
- 작업 집합 및 작업 생성, 수정, 삭제 기능
- 체크리스트 기능
- 루틴 생성, 수정, 삭제 기능
- 태그와 해시태그를 통한 일정, 작업 검색 및 필터링 기능

**비기능적 요구 사항**

- 높은 가용성
- 빠른 응답 시간
- 확장성
- 보안 (사용자 데이터 보호)

### 2. 시스템 개요

**시스템의 목적과 목표**

- 사용자가 일정과 작업을 효율적으로 관리할 수 있는 플랫폼 제공
- 사용자 친화적인 인터페이스로 작업 및 일정 관리의 편의성 증대

**주요 사용자**

- 일반 사용자 (개인 일정 및 작업 관리)

**운영 환경**

- 클라우드 기반 배포 -> AWS
- Linux 서버
- MariaDB 데이터베이스

### 3. 아키텍처 스타일 및 패턴

**아키텍처 스타일**

- 마이크로서비스 아키텍처 (Microservices Architecture)

**디자인 패턴**

- Singleton 패턴 (Configuration 관리)
- Factory 패턴 (객체 생성)
- Observer 패턴 (이벤트 알림)
- Repository 패턴 (데이터 접근 계층 분리)

### 4. 구성 요소 설계

**모듈**

- 사용자 관리 서비스 (User Service)
- 일정 관리 서비스 (Schedule Service)
- 작업 집합 관리 서비스 (Task Set Service)
- 작업 관리 서비스 (Task Service)
- 체크리스트 관리 서비스 (Checklist Service)
- 루틴 관리 서비스 (Routine Service)
- 태그 관리 서비스 (Tag Service)
- 해시태그 관리 서비스 (Hashtag Service)

**인터페이스**

- RESTful API
- gRPC (마이크로서비스 간 통신)

**데이터 흐름**

- 사용자는 프론트엔드에서 API를 호출하여 필요한 데이터를 서버에서 받아옴
- 각 서비스는 독립적으로 데이터베이스와 통신하고 필요한 로직을 처리

### 5. 데이터베이스 설계

**데이터 모델**

- Schedule 테이블, Task Set 테이블, Task 테이블, Checklist 테이블, Routine 테이블, Tag 테이블, Hashtag 테이블, User 테이블

**ERD**



**데이터베이스 선택**

- PostgreSQL (관계형 데이터베이스)

### 6. 통합 및 상호 운용성

**API 설계**

- 사용자 관리 API: /api/users, /api/users/{id}
- 일정 관리 API: /api/schedules, /api/schedules/{id}
- 작업 집합 관리 API: /api/tasksets, /api/tasksets/{id}
- 작업 관리 API: /api/tasks, /api/tasks/{id}
- 체크리스트 관리 API: /api/checklists, /api/checklists/{id}
- 루틴 관리 API: /api/routines, /api/routines/{id}
- 태그 관리 API: /api/tags, /api/tags/{id}
- 해시태그 관리 API: /api/hashtags, /api/hashtags/{id}

**메시징 시스템**

- RabbitMQ: 이벤트 기반 통신

**서비스 연동**

- 외부 인증 서비스 (OAuth 2.0)

### 7. 보안 설계

**인증 및 인가**

- JWT (JSON Web Token) 기반 인증
- OAuth 2.0 기반 인가

**데이터 보호**

- HTTPS를 통한 데이터 전송 암호화
- AES 암호화를 통한 데이터 저장

**보안 정책**

- 강력한 비밀번호 정책
- 정기적인 보안 감사

### 8. 성능 및 확장성

**성능 요구 사항**

- 평균 응답 시간 200ms 이하
- 최대 1000명 동시 사용자 처리

**부하 분산**

- AWS ELB (Elastic Load Balancer)

**확장성 계획**

- 마이크로서비스 수평 확장 (Auto Scaling)

### 9. 장애 복구 및 고가용성

**장애 대응 전략**

- 장애 발생 시 자동 페일오버
- 서비스 중단 시 자동 복구

**백업 및 복구**

- 매일 데이터베이스 백업
- 백업 데이터의 주기적인 검증

**고가용성**

- 다중 데이터 센터 배포
- 클러스터링 (Database 및 Cache)

### 10. 테스트 및 검증

**테스트 계획**

- 단위 테스트: 각 서비스의 기능별 테스트
- 통합 테스트: 서비스 간 상호작용 테스트
- 부하 테스트: JMeter를 사용한 부하 테스트

**단위 테스트**

- 각 서비스별로 JUnit을 사용한 테스트 코드 작성

**통합 테스트**

- 각 API에 대해 Postman을 사용한 통합 테스트 스크립트 작성

**부하 테스트**

- 최대 트래픽 조건에서 시스템 성능 측정

### 11. 문서화

**설계 문서**

- 전체 시스템 아키텍처 설명서
- 각 마이크로서비스의 상세 설계 문서

**사용자 가이드**

- 사용자 매뉴얼
- 관리자 매뉴얼

**API 문서**

- Swagger를 이용한 자동화된 API 문서 생성

### 12. 유지보수 및 운영 계획

**운영 절차**

- 배포 자동화 (CI/CD 파이프라인)
- 정기적인 시스템 모니터링

**모니터링 및 로깅**

- Prometheus와 Grafana를 사용한 모니터링
- ELK Stack을 사용한 로깅

**업데이트 및 패치 관리**

- Git을 사용한 버전 관리
- 정기적인 보안 패치 적용