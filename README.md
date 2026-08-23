## 프로젝트 설명

> 여러 기업 기술 블로그 글을 한 곳에서 발견하고, 서비스 이용자들끼리 기술에 대한 생각/의견을 다른 이용자들과 나누는 기술 콘텐츠 커뮤니티

- 서비스명: 개발바닥 🐾
- 기술 콘텐츠 게시판명: 개발자국
- 슬로건: 기업 기술팀이 남긴 발자국을 따라가다

기업 기술 블로그의 원문과 개발자들의 의견을 한곳에서 탐색하는 커뮤니티 서비스 **개발바닥**의 백엔드 레파지토리입니다.

## 아키텍처
<img width="842" height="716" alt="image" src="https://github.com/user-attachments/assets/81e11b1c-44f7-410e-9ff3-5db66918cfce" />

## ERD 설계
<img width="2500" height="819" alt="image" src="https://github.com/user-attachments/assets/cb1231f2-24e1-49ef-9cb3-c70da4f88d42" />

## 구현 기능

### 회원과 인증

| 기능 | 구현 내용 |
| --- | --- |
| 회원가입 | 이메일·비밀번호·닉네임과 선택 프로필 이미지를 `multipart/form-data`로 등록 |
| 로그인 | 이메일·비밀번호 검증 후 JWT access token과 HttpOnly refresh cookie 발급 |
| 토큰 재발급 | refresh cookie 검증, access token 재발급, refresh token 회전 |
| 로그아웃 | 저장된 refresh token 삭제 및 cookie 만료 처리 |
| 마이페이지 | 내 정보 조회, 닉네임·프로필 이미지 수정, 비밀번호 변경 |
| 회원 탈퇴 | 사용자 레코드를 유지하면서 탈퇴 표시하고 이메일·닉네임을 비식별 값으로 변경 |

### 게시글과 커뮤니티 활동

| 기능 | 구현 내용 |
| --- | --- |
| 게시글 목록 | 발행 글을 최신순으로 페이지 조회하고 좋아요·댓글 수를 함께 반환 |
| 게시글 상세 | 본문, 작성자, 댓글·답글, 좋아요 여부·개수, 조회수, 신고 상태 반환 |
| 게시글 작성 | `FE`, `BE`, `AI` 카테고리의 토론 글 발행 |
| 게시글 수정·삭제 | 작성자만 부분 수정·삭제 가능하며 수정 전후 내용은 이력으로 저장 |
| 임시저장 | 임시 글 생성, 내 임시 글 목록·상세 조회, 재저장, 삭제, 최종 발행 |
| 댓글 | 발행 게시글에 댓글 작성, 작성자 본인의 댓글 수정·삭제 |
| 답글 | 댓글 또는 같은 댓글 묶음의 특정 답글을 대상으로 답글 작성·수정·삭제 |
| 좋아요 | 게시글 좋아요·취소와 사용자별 중복 좋아요 방지 |
| 조회수 | 로그인 사용자의 게시글 최초 상세 조회만 1회 반영 |
| 신고 | 신고 사유 저장, 사용자별 중복 신고 방지, 5회 누적 시 게시글 블라인드 |

### 기업 기술 아티클

| 기능 | 구현 내용 |
| --- | --- |
| 기업 목록 | 기술 블로그 수집 대상 기업과 활성 상태 조회 |
| 아티클 목록 | 전체 또는 기업별 기술 글을 페이지 단위로 조회 |
| 원문 연결 | 아티클마다 기업·제목·발행일·원문 URL을 제공해 기술 블로그로 이동 |
| 멀티 소스 수집 | 카카오, 네이버 D2, 토스, 쿠팡, 우아한형제들, 당근, 올리브영의 RSS·Atom·HTML 수집 |
| 중복·변경 처리 | 정규화한 원문 URL로 중복을 판별하고 기존 아티클의 메타데이터 갱신 |
| 안전 실행 | dry-run, 대상 소스 선택, 수집 시작일, 요청 지연·재시도·응답 크기 제한 지원 |

### 구독과 알림

| 기능 | 구현 내용 |
| --- | --- |
| 기업 구독 | 기업 구독, 구독 취소, 내 구독 목록 조회, 해제한 구독 재활성화 |
| 댓글 알림 | 내 게시글의 새 댓글, 내 댓글·답글에 달린 새 답글 알림 생성 |
| 기업 새 글 알림 | 구독 기업에 새 기술 아티클이 저장되면 활성 구독자별 알림 생성 |
| 알림 센터 | 최신순 페이지 조회, 읽지 않은 개수 조회, 개별·전체 읽음 처리 |
| 실시간 갱신 | Bearer 인증 SSE 연결, 다중 탭 지원, heartbeat와 연결 정리 |
| 이벤트 안정성 | 알림 DB 커밋 후 SSE 전송, 중복 알림 방지, 기업별 신호 1초 배치 |

### 이미지

- JPEG·PNG·WebP·GIF 업로드를 검증해 로컬 파일 시스템에 저장합니다.
- 저장된 파일의 공개 URL을 반환하고 `/uploads/**` 경로로 조회할 수 있습니다.

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| 런타임 | Java 21, Gradle 9.5.1 |
| 애플리케이션 | Spring Boot 4.0.6, Spring MVC, Validation |
| 인증·보안 | Spring Security, JJWT 0.12.6, BCrypt |
| 데이터 | Spring Data JPA, JDBC, MySQL 8, Flyway |
| 크롤링 | Jsoup 1.23.1, RSS, Atom, 정적 HTML |
| 테스트·품질 | JUnit Platform, Spring MVC Test, JaCoCo 0.8.12 |
| 운영 | Docker, GHCR, GitHub Actions, EC2 |

## 프로젝트 구조

```text
src/main/java/com/hennie/springdatajpa
├── auth/                 # JWT, refresh token, Spring Security
├── crawler/              # HTTP client, 피드·HTML parser, 일회성 runner
├── domain/
│   ├── user              # 회원과 프로필
│   ├── post              # 게시글, 임시저장, 수정 이력
│   ├── comment           # 댓글과 답글
│   ├── like, report      # 좋아요와 신고
│   ├── enterprise        # 수집 대상 기업
│   ├── techarticle       # 기술 아티클 조회와 생성 이벤트
│   ├── subscription      # 기업 구독
│   ├── notification      # 알림 REST API, 이벤트, SSE
│   └── image             # 이미지 저장과 정적 리소스 제공
└── global/               # CORS, 예외 처리, 공통 응답

src/main/resources
├── application*.yaml     # 공통·개발·운영·크롤링 프로필
└── db/migration/         # 운영 Flyway 마이그레이션
```

## API 개요

응답 본문은 공통적으로 `message`와 `data` 필드를 사용합니다. 보호 API에는 다음 헤더가 필요합니다.

```http
Authorization: Bearer <access-token>
```

| 기능 | 대표 경로 | 접근 |
| --- | --- | --- |
| 회원가입·로그인·토큰 재발급 | `/users/signup`, `/users/login`, `/users/token/refresh` | 공개 |
| 게시글 목록·상세 | `GET /posts`, `GET /posts/{id}` | 공개 |
| 게시글·임시저장·댓글·좋아요·신고 | `/posts/**` 변경 요청 | Bearer 인증 |
| 기술 아티클·기업 조회 | `GET /tech-articles`, `GET /enterprises` | 공개 |
| 기업 구독 관리 | `/enterprise-subscriptions` | Bearer 인증 |
| 알림 목록·읽음 처리 | `/notifications`, `/notifications/unread-count` | Bearer 인증 |
| 실시간 알림 신호 | `GET /notifications/stream` | Bearer 인증, SSE |
| 프로필·비밀번호·회원 탈퇴 | `/users/myInfo`, `/users/password` | Bearer 인증 |
| 이미지 업로드·조회 | `POST /images`, `GET /uploads/**` | 업로드 인증, 조회 공개 |

## 핵심 기능 상세

### 여러 기업의 기술 글을 하나의 아티클 모델로 통합

기업마다 제공 방식이 다른 기술 블로그를 사용자가 같은 화면에서 탐색할 수 있도록 공통 수집 파이프라인으로 통합했습니다.

```text
RSS·Atom·HTML 원문
        ↓ 소스별 파싱
제목·URL·발행일 추출
        ↓ 날짜 필터·URL 정규화·실행 내 중복 제거
기존 URL 일괄 조회
        ├── 신규 글 ──> TechArticle 저장 ──> 생성 이벤트 발행
        ├── 변경 글 ──> 제목·발행일 갱신
        └── 동일 글 ──> 건너뛰기
```

- 카카오, 네이버 D2, 토스, 쿠팡, 우아한형제들, 당근, 올리브영의 RSS·Atom·정적 HTML을 지원합니다.
- 활성화된 기업만 수집하고, 기본적으로 2025년 1월 1일 이후 발행된 글만 가져옵니다.
- 상대 URL과 추적 parameter를 정리한 canonical URL을 `original_url`로 사용합니다. 실행 중 `Set`과 DB 유니크 제약을 함께 사용해 같은 원문이 여러 번 저장되는 것을 방지합니다.
- 신규 글에만 `TechArticleCreatedEvent`를 발행합니다. 기존 글의 제목·발행일 갱신은 구독자에게 새 글 알림을 만들지 않습니다.
- 소스별 `fetched`, `inserted`, `updated`, `skipped`, `failed`, 소요 시간을 남겨 한 소스의 실패와 전체 실행 결과를 구분할 수 있습니다.

### 작성부터 상호작용까지 이어지는 개발 토론

게시글은 `DRAFT`와 `PUBLISHED` 상태를 구분합니다. 작성자는 내용이 완성되기 전에는 같은 게시글을 반복해서 임시저장하고, 최종 발행 시 새 게시글을 만들지 않고 기존 임시 글의 상태를 전환할 수 있습니다. 임시 글과 발행 글의 수정·삭제는 작성자에게만 허용합니다.

발행 후에는 다음 상호작용을 제공합니다.

- 게시글 수정 전후의 제목·내용·카테고리를 `PostEditHistory`에 저장합니다.
- 로그인 사용자의 첫 상세 조회만 `PostView`로 기록해 중복 조회수 증가를 막습니다.
- 좋아요와 신고는 사용자·게시글 조합을 유일하게 관리하며, 신고가 5회 누적되면 게시글을 블라인드합니다.
- 댓글과 답글은 하나의 `Comment` 엔티티로 관리합니다. `parent`는 화면에 표시할 댓글 묶음을, `replyTo`는 실제로 답변한 댓글이나 답글을 가리킵니다. 따라서 답글 깊이는 한 단계로 유지하면서 특정 답글을 대상으로 대화를 이어갈 수 있습니다.
- 댓글 삭제는 행을 제거하지 않고 삭제 상태와 대체 문구를 남깁니다. 답글 구조는 유지하되 삭제된 댓글·탈퇴 회원의 식별 정보는 응답에서 숨깁니다.

### 구독 상태와 신규 글을 연결하는 알림 파이프라인

기업 구독은 사용자·기업별 하나의 관계로 관리합니다. 구독 취소 시 행을 삭제하지 않고 비활성화하며, 다시 구독하면 같은 행을 활성화합니다. 신규 기술 아티클이 저장되면 다음 흐름으로 활성 구독자에게 알림을 생성합니다.

```text
신규 TechArticle 커밋
        ↓ AFTER_COMMIT
활성 기업·활성 구독자 조회
        ↓ 탈퇴 회원·이미 알림받은 사용자 제외
사용자별 Notification 저장
        ↓ 알림 트랜잭션 AFTER_COMMIT
SSE 갱신 신호 전송
```

- 기업 신규 글 알림은 `"기업명에 새로운 기술 게시글이 등록되었습니다."` 문구와 아티클·기업 식별자를 저장합니다.
- 게시글 댓글은 작성자에게, 답글은 실제 `replyTo` 대상 작성자에게 알림을 생성하며 자기 자신에게는 알림을 만들지 않습니다.
- 사용자·알림 유형·아티클 또는 댓글 조합에 유니크 제약을 적용해 같은 활동의 중복 알림을 방지합니다.
- 알림 목록과 읽음 상태는 MySQL에 영속화하고 REST API로 조회합니다. SSE는 새 알림을 즉시 인지하기 위한 신호이므로 연결이 끊겨도 저장된 상태를 다시 복구할 수 있습니다.
- 동일 기업의 글이 한 번에 여러 건 수집되면 알림 레코드는 글마다 유지하고, 화면 갱신용 SSE만 사용자·기업별 최신 이벤트로 합쳐 1초 단위로 보냅니다.

### access token과 refresh cookie를 분리한 인증

로그인 후 보호 API에는 JWT access token을 `Authorization: Bearer` 헤더로 전달합니다. 수명이 긴 refresh token은 JavaScript에서 직접 읽을 수 없는 HttpOnly cookie로 전달하고 서버 DB에도 저장합니다.

- 로그인할 때 사용자의 기존 refresh token을 제거하고 새 토큰 하나를 저장합니다.
- 재발급할 때 기존 refresh token을 삭제하고 새 refresh token으로 회전합니다.
- 로그아웃과 비밀번호 변경 시 저장된 refresh token을 제거합니다. 비밀번호가 변경되면 다른 기기도 다시 로그인해야 합니다.
- 회원 탈퇴는 작성한 게시글과 댓글의 관계를 유지하기 위해 소프트 삭제하며, 이메일·닉네임을 재사용 가능한 비식별 값으로 변경합니다.
- Spring Security는 회원가입·로그인·공개 목록 조회와 Bearer 인증이 필요한 작성·구독·알림 API의 경계를 구분합니다.

## 설계 의사결정과 트레이드오프

### SSE는 알림 데이터가 아니라 갱신 신호로 사용

알림은 서버에서 클라이언트로만 전달하면 되므로 양방향 WebSocket보다 HTTP 기반 SSE를 선택했습니다. 실제 알림 내용과 읽음 상태는 MySQL과 REST API가 관리하고, SSE는 새 데이터가 생겼음을 알려 화면의 재조회를 유도합니다.

- **장점:** 연결 구조가 단순하고, 일시적으로 SSE 이벤트를 놓쳐도 재연결 후 REST 조회로 상태를 복구할 수 있습니다.
- **비용:** 실시간 신호를 받을 때 REST 요청이 한 번 더 발생합니다.
- **일관성:** `NotificationCreatedEvent`는 `AFTER_COMMIT`에서 처리해 롤백된 알림이 클라이언트에 먼저 전달되지 않게 했습니다.

### 기업 알림은 1초 동안 사용자·기업 단위로 병합

크롤링 한 번에 같은 기업의 글이 여러 건 저장될 수 있습니다. 모든 생성 이벤트를 즉시 보내면 브라우저가 짧은 시간에 알림 목록을 반복 조회하므로 `(recipientId, enterpriseId)`별 최신 신호만 보관했다가 1초마다 전송합니다. 알림 레코드는 글마다 모두 남고, SSE 신호만 병합됩니다.

- **장점:** 알림 데이터의 손실 없이 네트워크 요청과 렌더링 횟수를 줄입니다.
- **비용:** 기업 새 글의 화면 반영이 최대 약 1초 늦어질 수 있습니다.

### 구독은 `PUT`, 읽음 처리는 `PATCH`

`PUT /enterprise-subscriptions/{enterpriseId}`는 “이 기업을 구독 중인 상태로 만든다”는 요청입니다. 같은 요청을 반복해도 구독 관계가 하나만 유지되며, 해제된 관계는 새 행을 만들지 않고 다시 활성화합니다. 사용자·기업 유니크 제약과 사용자 행의 비관적 쓰기 잠금으로 동시 요청의 중복 생성을 방어합니다.

`DELETE`는 구독 관계를 물리적으로 지우지 않고 상태를 비활성화합니다. 반면 알림 읽음 처리는 알림 전체를 교체하는 것이 아니라 `readAt` 한 필드만 변경하므로 `PATCH`를 사용합니다.

### 애플리케이션 검사와 DB 제약을 함께 사용

서비스 계층에서 중복 좋아요·신고·구독·알림을 먼저 검사해 의미 있는 오류를 반환합니다. 동시에 구독 `(user_id, enterprise_id)`, 기술 아티클 `original_url`, 알림 수신자·유형·대상 조합에 유니크 제약을 두어 경합 상황에서도 DB가 마지막 일관성 경계가 되도록 했습니다.

### 크롤러는 반복 실행 가능한 가져오기 작업으로 분리

크롤러는 API 서버의 주기 작업이 아니라 `crawl` 프로필에서 한 번 실행되는 `ApplicationRunner`입니다. 운영 스케줄과 실행 시점은 인프라에서 결정하고, 백엔드는 수집·정규화·중복 판별·저장만 담당합니다.

- URL을 canonicalize한 뒤 실행 중 `Set`과 DB의 `original_url` 유니크 제약으로 중복을 줄입니다.
- dry-run을 기본값으로 두어 파서 변경이나 대상 사이트 변경을 DB 반영 전에 확인합니다.
- `published-from`, 요청 간 지연, timeout, 제한된 재시도, 최대 응답 크기로 수집 범위를 통제합니다.
- 소스 하나가 실패해도 결과를 소스별로 기록하고 나머지 소스 수집을 계속합니다.

### 개발과 운영의 스키마 전략을 분리

로컬 `development` 프로필은 빠른 개발을 위해 Hibernate `update`를 사용합니다. 운영 `production` 프로필은 Flyway가 스키마 변경 이력을 관리하고 Hibernate는 `validate`만 수행합니다. 로컬 편의성과 운영 재현성을 분리한 대신, 엔티티 변경 시 Flyway 파일을 빠뜨리지 않는 관리가 필요합니다.

## 핵심 처리 흐름

```text
기술 블로그 ──수집·정규화──> TechArticle 저장
                                │
                                └── 생성 이벤트 ──> 활성 구독자 알림 저장
                                                        │
React 화면 <── REST 목록·읽음 상태 ── MySQL <── 트랜잭션 커밋
    │                                                   │
    └──────────── SSE 갱신 신호 <── AFTER_COMMIT ───────┘
```

일반 API 요청은 `Controller → Service → Repository → MySQL` 순서로 처리합니다. 알림 이벤트는 관련 데이터가 성공적으로 커밋된 뒤에만 전송하므로, 클라이언트가 SSE 신호를 받은 시점에는 REST API에서 영속화된 알림을 다시 조회할 수 있습니다.

기업 새 글 알림은 짧은 시간에 여러 글이 수집될 때 브라우저 렌더링과 재조회가 과도해지지 않도록 사용자·기업별 최신 신호를 모아 1초 단위로 전송합니다. SSE 연결은 사용자별 여러 탭을 지원하고 25초 heartbeat, 타임아웃·오류 정리를 수행합니다.

## 현재 한계와 개선 방향

| 현재 구현 | 한계 | 개선 방향 |
| --- | --- | --- |
| 게시글 목록을 전체 조회 후 애플리케이션에서 정렬·페이지 분할 | 데이터 증가 시 메모리 사용량이 커지고 좋아요·댓글 집계 쿼리가 반복됨 | DB 조건·정렬·페이지네이션과 집계 쿼리로 이전 |
| 기술 아티클 페이지 조회에 명시적 정렬 조건이 없음 | DB 실행 계획에 따라 목록 순서가 달라질 수 있음 | `publishedAt`, `id` 기반의 안정적인 복합 정렬 추가 |
| SSE 연결과 1초 배치 상태를 애플리케이션 메모리에 보관 | 여러 백엔드 인스턴스가 서로의 연결과 이벤트를 알 수 없음 | Redis Pub/Sub 또는 메시지 브로커와 인스턴스별 fan-out 도입 |
| Spring 트랜잭션 이벤트를 프로세스 내부에서 전달 | DB 커밋 직후 프로세스가 종료되면 후속 알림 작업이 유실될 수 있음 | Transactional Outbox와 재시도 가능한 비동기 소비자 도입 |
| Jsoup 기반 RSS·Atom·정적 HTML 수집 | JavaScript 렌더링 페이지나 DOM 변경에 취약함 | 소스별 파서 모니터링, 공식 피드 우선, 필요 시 브라우저 기반 수집 검토 |
| 이미지를 로컬 디스크에 저장 | 다중 인스턴스에서 파일 공유와 확장이 어려움 | S3 호환 오브젝트 스토리지와 CDN으로 이전 |
| 탈퇴 시 사용자만 소프트 삭제 | 기존 refresh token을 즉시 제거하는 처리가 없음 | 탈퇴 트랜잭션에서 refresh token을 함께 삭제하고 보안 회귀 테스트 추가 |
| refresh token 회전과 만료 정보 응답 | 회전의 삭제·저장에 명시적 서비스 트랜잭션이 없고 로그인·재발급의 `expiresIn` 단위와 값이 일관되지 않음 | 회전 전체를 단일 트랜잭션으로 묶고 설정값 기반 초 단위 응답으로 통일 |


## 로컬 실행

### 1. 요구 사항

- JDK 21
- MySQL 8.x
- 저장소에 포함된 Gradle Wrapper

MySQL에 애플리케이션 계정이 접근할 수 있는 `devbadak` 데이터베이스를 준비합니다.

### 2. 환경 변수

저장소 루트에 `.env`를 만들고 개발 프로필과 Base64로 인코딩한 JWT 서명 키를 설정합니다. `.env`는 Git 추적에서 제외되며 실제 비밀값을 커밋하면 안 됩니다.

```dotenv
SPRING_PROFILES_ACTIVE=development
JWT_SECRET=<base64-encoded-secret-at-least-32-bytes>

DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=devbadak
DB_USERNAME=devbadak
DB_PASSWORD=<local-database-password>
```

선택 설정에는 토큰 만료 시간(`JWT_ACCESS_TOKEN_EXP_SECONDS`, `JWT_REFRESH_TOKEN_EXP_SECONDS`), refresh cookie 보안 속성, `CORS_ALLOWED_ORIGINS`, 이미지 저장 경로(`IMAGE_UPLOAD_DIRECTORY`)와 공개 URL(`IMAGE_BASE_URL`)이 있습니다.

> 기본 프로필은 `production`입니다. 로컬에서는 `SPRING_PROFILES_ACTIVE=development`를 명시하세요.

### 3. 애플리케이션 실행

```bash
./gradlew bootRun
```

API는 기본적으로 `http://localhost:8080`에서 실행됩니다. 로컬 프론트엔드 `http://localhost:5173`은 `/api` 요청을 백엔드로 프록시합니다.

## 크롤러 실행

`crawl` 프로필은 웹 서버 없이 한 번 수집한 뒤 종료하며, 기본값은 DB에 반영하지 않는 dry-run입니다.

```bash
# 모든 활성 소스의 수집 결과만 확인
./gradlew bootRun --args='--spring.profiles.active=development,crawl --crawler.dry-run=true'

# 특정 소스만 실제 로컬 DB에 반영
./gradlew bootRun --args='--spring.profiles.active=development,crawl --crawler.sources=KAKAO,TOSS --crawler.dry-run=false'
```

실제 적재 전에는 dry-run 로그의 소스별 `fetched`, `inserted`, `updated`, `skipped`, `failed`를 확인하세요. 운영 크롤링의 DB 연결과 실행 방식은 [인프라 저장소](https://github.com/100-hours-a-week/KTB4_Hennie_INFRA)에서 관리합니다.

## 프로필과 데이터베이스

| 프로필 | 스키마 관리 | 웹 서버 | 용도 |
| --- | --- | --- | --- |
| `development` | Flyway 비활성화, Hibernate `update` | 활성 | 로컬 개발 |
| `production` | Flyway 실행, Hibernate `validate` | 활성 | 운영 API |
| `crawl` | Hibernate DDL 비활성화 | 비활성 | 일회성 아티클 수집 |

운영 스키마는 `src/main/resources/db/migration`의 Flyway 마이그레이션으로 관리합니다. 엔티티 변경 시 기존 마이그레이션을 수정하지 말고 새 버전 파일을 추가해야 하며, 운영 스키마와 엔티티가 다르면 애플리케이션 기동이 실패합니다.

## 테스트와 빌드

핵심 테스트는 구현 세부사항보다 상태 변화와 이벤트 경계를 검증합니다.

| 테스트 범위 | 검증 내용 |
| --- | --- |
| 회원 서비스 | 로그인 실패, refresh token 저장·회전, 로그아웃, 프로필·비밀번호·탈퇴 규칙 |
| 기업 구독 | 신규 구독, 중복 요청, 비활성화, 같은 행 재활성화, 비활성 기업 거부 |
| 아티클 가져오기 | 신규 글만 생성 이벤트 발행, 메타데이터 갱신, 중복 건너뛰기, dry-run |
| 알림 생성 | 자기 알림 제외, 수신자·아티클별 중복 방지, 메시지와 이벤트 계약 |
| 트랜잭션 이벤트 | 커밋 전 미전송, 커밋 후 전송, 롤백 시 SSE 미전송 |
| SSE 연결 | 다중 연결 등록·정리, 전송 실패 제거, heartbeat, 사용자·기업별 배치 |
| 보안 경계 | Bearer token이 없는 SSE 요청 거부와 인증 사용자 연결 |

```bash
# 단위·통합 테스트와 JaCoCo 리포트 생성
./gradlew test

# 커버리지 기준까지 검증
./gradlew test jacocoTestCoverageVerification

# 실행 가능한 JAR 빌드
./gradlew build
```

테스트 결과는 `build/reports/tests/test/index.html`, 커버리지는 `build/reports/jacoco/test/html/index.html`에서 확인할 수 있습니다. 현재 `jacocoTestCoverageVerification`은 사용자 서비스의 브랜치 커버리지 최소 기준을 충족하지 못하면 실패하며, Pull Request CI는 `./gradlew test`와 리포트 업로드를 수행합니다.

## 배포

`Dockerfile`은 Java 21로 `bootJar`를 빌드하고 비루트 사용자로 실행하는 런타임 이미지를 만듭니다. `main` 브랜치 배포 workflow는 테스트 후 이미지를 GHCR에 push하고, EC2의 인프라 Compose 구성으로 백엔드 컨테이너를 교체합니다. MySQL·프론트엔드·볼륨·운영 환경 변수 등 통합 환경은 [Devbadak Infra](https://github.com/100-hours-a-week/KTB4_Hennie_INFRA)에서 확인할 수 있습니다.

## 관련 저장소
| 저장소                                                                        | 역할                             |
|----------------------------------------------------------------------------|--------------------------------|
| [KTB4_Hennie_FE](https://github.com/100-hours-a-week/KTB4_Hennie_FE)       | 프론트엔드 저장소                      |
| [KTB4_Hennie_INFRA](https://github.com/100-hours-a-week/KTB4_Hennie_INFRA) | 프론트엔드·백엔드·데이터베이스 통합 실행과 배포 인프라 |
