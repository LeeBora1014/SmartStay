# Smart Stay

호텔 객실 예약과 룸서비스 주문·결제를 통합 관리하는 사용자·관리자 웹서비스입니다.

## 프로젝트 소개

- 개발 기간: 2025.01–2025.03
- 개발 기관: 우리인재개발원
- 팀명: Look At Me (5인 팀 프로젝트)
- 담당: 이보라(Bora Lee) — 팀장, 객실 예약·장바구니·룸서비스 주문·결제 개발, AWS 배포

본 저장소는 당시 팀 프로젝트의 결과물을 보존하고 개인 개발 경험을 소개하기 위한 포트폴리오용 저장소입니다. 팀 전체의 소스코드를 포함하며, 모든 기능을 개인이 개발한 것은 아닙니다. 공개용으로 기존 인증 정보와 배포 설정을 외부화하고 문서를 정리했습니다.

## 기술 환경

| 구분 | 기술 |
|---|---|
| Backend | Java 21, Spring Boot 3.4.1, Spring MVC, Spring Data JPA, JPQL, Spring Security |
| Database | MariaDB |
| Frontend | Thymeleaf, HTML, CSS, JavaScript, jQuery, Ajax, Bootstrap, Flatpickr |
| External services | Iamport(PortOne), Kakao Maps, SMTP |
| Infrastructure | AWS EC2, RDS, S3, Tomcat |
| Build / Collaboration | Gradle, Git, GitHub |

## 주요 기능

- 사용자: 호텔·객실 조회, 객실 예약, 룸서비스 주문, 장바구니, 결제, 예약·주문 내역, 리뷰 및 문의
- 관리자: 호텔·객실·룸서비스 상품 관리, 예약·주문 상태 관리, 회원 및 게시판 관리

## 개인 담당 업무

### 객실 예약 및 주문

- JPQL을 활용한 예약 기간 중복 검사 및 예약 가능 날짜 조회
- Flatpickr와 Ajax를 활용한 예약 불가 날짜 선택 제한
- 예약·주문 상태 관리, 조건별 검색 및 페이징
- 숙박일 및 총액 계산, 연박·다중 객실 예약 관련 오류 수정

### 장바구니 및 결제

- 객실과 룸서비스 항목을 구분한 장바구니 CRUD 및 선택 결제
- Iamport API를 활용한 사전 결제 정보 등록 및 서버 측 금액 검증, 불일치 시 결제 취소 요청
- JPA 트랜잭션을 활용한 결제·예약·주문 정보 연계 저장 및 장바구니 항목 삭제

### AWS 및 협업

- EC2 배포, RDS MariaDB 연동, S3 이미지 업로드·삭제 및 썸네일 처리
- 배포 환경에 맞춘 이미지 관리 코드 수정 및 연동 오류 대응
- 요구사항 정의, ERD 및 API 명세 작성 참여, 일정 관리, 코드 검토 및 통합

## 구현 사례

### 예약 기간 검사

기존 예약과 신규 예약의 기간이 겹치는지 다음 조건으로 검사합니다.

```sql
r.in_date < :out_date AND r.out_date > :in_date
```

체크아웃 날짜와 다음 체크인 날짜가 동일한 경우에는 기간 중복으로 판단하지 않습니다. 이 조건은 기간 검사이며 동시 요청에 대한 동시성 제어를 보장하지 않습니다.

### 결제 검증 및 데이터 연계

사전 결제 정보를 DB에 저장하고 결제 API에서 조회한 실제 금액과 비교합니다. 금액 불일치 시 취소 API를 요청하는 로직을 구현했습니다. 결제 처리 서비스는 관련 예약·주문·결제 정보 저장 및 장바구니 항목 삭제에 트랜잭션을 활용합니다. 전체 결제 흐름에 대한 보안 인증이나 운영 수준의 검증을 의미하지는 않습니다.

## 프로젝트 구조

```text
src/main/java/com/lookatme/smartstay/
  config/       환경 및 보안 설정
  controller/   요청 처리
  service/      비즈니스 로직
  repository/   데이터 접근
  entity/       JPA 엔티티
  dto/          데이터 전달 객체
  Util/         파일 처리 등
src/main/resources/
  templates/    Thymeleaf 화면
  static/       정적 리소스
  application.properties
src/test/       기존 테스트 코드
```

## 실행 환경 구성

JDK 21, MariaDB 및 외부 서비스 계정이 필요합니다. MariaDB에 별도의 `smartstay` 개발용 데이터베이스를 생성하고 `.env.example`에 안내된 값을 운영체제 또는 IDE 실행 환경변수로 설정합니다. `.env` 파일을 만드는 것만으로 Spring Boot가 자동 로드하지는 않습니다.

Windows PowerShell에서 환경변수를 설정한 뒤:

```powershell
.\gradlew.bat bootRun
```

macOS/Linux:

```bash
bash ./gradlew bootRun
```

기본 접속 주소: `http://localhost:8080`

S3 이미지 접근 권한, Kakao Maps 허용 도메인, PortOne 테스트 결제 채널, SMTP 설정은 각자의 개발 환경에 맞게 구성해야 합니다. 기존 운영 DB나 실제 결제 채널을 연결하지 마세요. 초기 서비스 데이터는 별도로 준비해야 할 수 있습니다.

## 공개용 정리 및 제한 사항

- 기존 DB, AWS, SMTP, 결제 및 지도 설정을 외부 환경변수로 분리했습니다.
- 기존 발표 자료 및 내부 회의록은 이 저장소에 포함하지 않았습니다.
- 원본의 기능 구현과 테스트 코드는 유지했습니다. 공개용 설정 변경 후 실제 서비스 재실행 및 외부 연동 검증은 완료하지 않았습니다.
- 교육용 프로젝트이며 운영 서비스의 보안성, 동시성 및 성능을 보장하지 않습니다.
