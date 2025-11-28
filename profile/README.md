# 🛵 배달 서비스 프로젝트 (Delivery Service Project)

Spring Boot와 Java 21을 기반으로 구축된 배달 플랫폼 백엔드 애플리케이션입니다.  
사용자 인증, 매장 관리, 메뉴 관리, 장바구니, 주문 및 결제(Toss Payments), 리뷰 시스템 등 배달 서비스에 필요한 핵심 기능을 제공합니다.

## 🛠 Tech Stack

### Backend
- **Language**: Java 21
- **Framework**: Spring Boot 3.x
- **Database**: PostgreSQL (Production), H2 (Test/Local)
- **ORM**: Spring Data JPA, QueryDSL
- **Security**: Spring Security, OAuth2 Resource Server
- **Auth Provider**: Keycloak
- **API Docs**: SpringDoc OpenAPI (Swagger)
- **Build Tool**: Gradle

### Infrastructure & External APIs
- **Container**: Docker, Docker Compose
- **CI/CD**: GitHub Actions (AWS EC2 Deploy)
- **Payment**: Toss Payments API
- **Map/Location**: Kakao Local API

## ✨ Key Features (주요 기능)

### 1. 사용자 관리 (User & Auth)
- **Keycloak 연동**: Keycloak을 이용한 회원가입, 로그인, 토큰 발급 및 검증.
- **프로필 관리**: 사용자 정보 수정, 비밀번호 변경, 주소지 관리 (다중 주소 지원).
- **권한 관리**: `CUSTOMER`, `OWNER`, `MANAGER`, `MASTER` 등 Role 기반 접근 제어.

### 2. 매장 관리 (Store)
- **CRUD**: 매장 등록, 정보 수정, 삭제 (Soft Delete 적용).
- **검색 및 필터링**: QueryDSL을 활용한 동적 검색 (지역, 카테고리, 키워드 등).
- **위치 기반**: Kakao API를 활용하여 주소를 위도/경도 좌표로 자동 변환 저장.
- **영업 관리**: 영업 시간 및 영업 요일 설정.

### 3. 메뉴 및 재고 (Menu & Item)
- **메뉴 관리**: 매장별 메뉴 등록 및 옵션(Option) 관리.
- **재고 관리**: 품절(OUT_OF_STOCK), 무제한(UNLIMITED), 수량 제한 관리.

### 4. 주문 및 장바구니 (Order & Cart)
- **장바구니**: Redis 대신 RDB를 활용한 장바구니 구현, 아이템 추가/수량 변경/삭제.
- **주문 프로세스**: 장바구니 -> 주문 생성 -> 결제 대기 -> 결제 승인 -> 배달 중 -> 배달 완료.
- **비동기 배달 시뮬레이션**: 주문 수락 시 `@Async`를 활용하여 배달 시작 및 완료 상태 변경을 시뮬레이션.

### 5. 결제 시스템 (Payment)
- **Toss Payments 연동**: 결제 승인 및 취소 로직 구현.
- **검증 로직**: 주문 금액과 결제 요청 금액의 무결성 검증.
- **실패 복구 스케줄러**: 결제 승인/취소 실패 시 `RetryScheduler`를 통해 자동 재시도 로직 수행.

### 6. 리뷰 시스템 (Review)
- **리뷰 작성**: 주문 완료 건에 대한 리뷰 및 평점 등록.
- **동시성 제어**: 낙관적 락(`@Version`)을 사용하여 다수의 리뷰가 동시에 작성될 때 매장 평점 및 리뷰 수 집계의 데이터 정합성 보장.

## 📂 Project Architecture & Roles

```text
com.zts.delivery
├── global          # 전역 설정, 예외 처리, 공통 엔티티 (BaseEntity 등)
├── user            # 회원 도메인 (Keycloak 연동)
├── store           # 매장 도메인
├── menu            # 메뉴(상품) 도메인
├── order           # 주문 및 장바구니 도메인
├── payment         # 결제 도메인 (Toss API)
└── review          # 리뷰 도메인
