# VetCore Application (`bespin-CORE/app`)

Spring PetClinic을 기반으로 확장한 **VetCore 희귀질환 치료 예약 플랫폼**의 Spring Boot 애플리케이션 저장소입니다.

## 프로젝트 개요

- **기반 구조:** 원본 패키지 `org.springframework.samples.petclinic` (`model`, `owner`, `system`, `vet`)을 유지하면서 VetCore 도메인 패키지를 확장합니다.
- **도메인 확장 패키지:**
  - `account`: 이메일 아이디 회원가입·소유 확인(`/verify-email`), 비밀번호 재설정(`/password/forgot`, `/password/reset`), 회원/스태프 인증 및 권한 관리 (Spring Security)
  - `reservation`: 희귀질환 치료 예약 접수·조회·변경·취소 (비즈니스 타임존 `Asia/Seoul`)
  - `mail`: 이메일 인증·비밀번호 재설정·예약 알림 메일(`mail_outbox` 기반 재시도 발송, 운영 환경 변수 `VETCORE_MAIL_*` 및 DR 스케줄링 제어 연계)
- **스키마 관리:** Flyway를 사용하지 않고 `src/main/resources/db/${database}/schema.sql`·`data.sql`의 멱등(idempotent) SQL로 스키마를 관리합니다.

## 기술 스택 및 요구 사양

| 항목 | 버전 / 구성 | 비고 |
| :--- | :--- | :--- |
| **Java** | Java 17+ | `pom.xml` (`java.version=17`), `build.gradle` (Toolchain 17) |
| **Framework** | Spring Boot `4.1.0` | `webmvc`, `data-jpa`, `thymeleaf`, `security`, `validation`, `cache` |
| **Database** | H2 (로컬 기본) / MySQL 8.4 (`mysql` 프로파일) | `mysql-connector-j`, `application-mysql.properties` |
| **Session** | Spring Session JDBC (`spring-boot-starter-session-jdbc`) | DB 기반 세션 공유(`server.servlet.session.timeout=30m`), 스키마는 `schema.sql` 관리 |
| **Observability** | Spring Boot Actuator + Micrometer Prometheus | `health`, `info`, `prometheus` 노출 → Grafana + VictoriaMetrics 연계 |
| **Build / Quality** | Maven Wrapper (`./mvnw`, 현재 주 검증 경로) & Gradle Wrapper (`./gradlew`) | `spring-javaformat`, `checkstyle` (`nohttp-checkstyle`) |

## 로컬 실행 및 테스트 명령

Maven(`pom.xml`)과 Gradle(`build.gradle`)이 함께 구성되어 있으며, 현재 CI·로컬 주 검증 경로는 Maven Wrapper입니다.

### Maven (권장)
```sh
# 기본 H2 인메모리 DB로 로컬 실행 (http://localhost:8080)
./mvnw spring-boot:run

# MySQL 프로파일로 실행
SPRING_PROFILES_ACTIVE=mysql ./mvnw spring-boot:run

# 컴파일 및 전체 테스트 실행
./mvnw test

# 코드 포맷 자동 정리 (spring-javaformat)
./mvnw spring-javaformat:apply
```

### Gradle
```sh
# 로컬 실행
./gradlew bootRun

# 포맷·Checkstyle·테스트 일괄 검증
./gradlew clean check
```

## 필수 환경 변수

실제 시크릿·도메인·이메일은 저장소에 커밋하지 않으며, 운영 환경에서는 AWS Secrets Manager / GCP Secret Manager와 External Secrets Operator(ESO)를 통해 주입합니다.

| 구분 | 환경 변수 | 예시 (플레이스홀더) | 설명 |
| :--- | :--- | :--- | :--- |
| **프로파일** | `SPRING_PROFILES_ACTIVE` | `mysql` (DR: `mysql,dr`) | 운영 DB 및 DR 프로파일 활성화 |
| **DB** | `MYSQL_URL` | `jdbc:mysql://<DB_HOST>:3306/petclinic?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Seoul` | MySQL 8.4 JDBC 접속 주소 |
| **DB** | `MYSQL_USER` | `<DB_USERNAME>` | 애플리케이션 DB 사용자 |
| **DB** | `MYSQL_PASS` | `<DB_PASSWORD>` | 애플리케이션 DB 비밀번호 |
| **메일** | `VETCORE_MAIL_ENABLED` | `true` (dev/DR: `false`) | 예약 알림 메일 발송 활성화 여부 |
| **메일** | `VETCORE_MAIL_BASE_URL` | `https://vetcore.example.com` | 메일 본문 링크 기준 URL |
| **메일** | `VETCORE_MAIL_DOMAIN` | `vetcore.example.com` | 발신 도메인 |
| **메일** | `MAIL_USERNAME` | `<SMTP_USERNAME>` | SMTP 인증 계정 (Secret 주입) |
| **메일** | `MAIL_PASSWORD` | `<SMTP_PASSWORD>` | SMTP 앱 비밀번호 (Secret 주입) |
| **DR 제어** | `VETCORE_SCHEDULING_ENABLED` | `true` (GCP DR 대기: `false`) | DR 환경에서 배치/대기 메일 스케줄링 중지 |
| **초기 스태프** | `PETCLINIC_STAFF_USERNAME` | `<STAFF_USERNAME>` | 최초 기동 시 스태프 계정 생성용 (선택) |
| **초기 스태프** | `PETCLINIC_STAFF_PASSWORD` | `<STAFF_PASSWORD>` | 최초 기동 시 스태프 비밀번호 (선택) |

## 포트 및 헬스체크 / 메트릭

- **외부 공개 앱 포트:** `8080` (`443 TLS -> Nginx(80) -> WAS(8080)` 경로로만 공개)
- **관리 포트 분리 목표:** `8081` (`MANAGEMENT_SERVER_PORT=8081`, 클러스터 내부 프로브 및 Prometheus 스크래핑 전용, 외부 Service·Nginx 비노출)
- **Actuator 노출 범위:** `health`, `info`, `prometheus` 외 엔드포인트 비노출 (`MANAGEMENT_ENDPOINT_HEALTH_SHOW_DETAILS=never`)
- **프로브 및 메트릭 경로:**
  - Kubernetes 프로브: `/actuator/health/liveness`, `/actuator/health/readiness` (Nginx 편의 경로 `/healthz` 및 내부 `/livez`, `/readyz`)
  - Prometheus 메트릭: `/actuator/prometheus` (Prometheus Agent → 기존 DR VPN 사설망 경유 GCP 중앙 VictoriaMetrics `remote_write`)

## 컨테이너 빌드 및 CI/CD 흐름

1. **불변 이미지 태그:** `latest` 태그는 금지하며, 커밋 해시 7자리(`SHA7`, 예: `vetcore/was:1a2b3c4`)와 운영 릴리스 태그(`prod-<yyyyMMdd>-<SHA7>`)를 사용합니다.
2. **멀티클라우드 이중 푸시:** `bespin-CORE/app`의 `main` 브랜치 빌드 통과 시 AWS OIDC / GCP WIF 인증으로 **AWS ECR**(`vetcore/was`) 및 **GCP Artifact Registry**에 동일 아티팩트를 푸시합니다(운영 이미지에 `spring-boot-devtools` 미포함 검증).
3. **GitOps 자동 반영:** CI가 `bespin-CORE/gitops`의 `overlays/aws-dev` 이미지 태그 갱신 PR을 생성·머지하고, 운영(`overlays/aws-prod`, `overlays/gcp-prod`)은 태그+`digest` 고정 PR 승인 후 **EKS / GKE의 Argo CD**가 Pull 방식으로 동기화합니다.

## 레거시 폴더 참고

- `app/k8s/` (`db.yml`, `petclinic.yml`)는 원본 Spring PetClinic 저장소에 포함된 샘플 매니페스트입니다.
- 실제 VetCore Kubernetes 배포 매니페스트(Web/WAS 분리, Kustomize 오버레이, ESO `ExternalSecret`)는 **`bespin-CORE/gitops`** 저장소에서 관리합니다.
