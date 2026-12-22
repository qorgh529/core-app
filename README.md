# VetCore App

> **안내**: 5인 팀 최종 프로젝트 VetCore의 코드를 팀원 동의를 받아 옮긴 사본입니다.
>
> - 원본: [bespin-CORE/app](https://github.com/bespin-CORE/app) (기준 커밋 [`4927f44`](https://github.com/bespin-CORE/app/commit/4927f449b3f5b04792fa380ff7f40dfd18a32fd3))
> - 기간: 2026.11~2026.12
> - 담당([qorgh529](https://github.com/qorgh529)): CI/CD, GitOps, 모니터링, 로그, 알림 / 비용 관리는 공동
> - 함께 보기: [core-infra](https://github.com/qorgh529/core-infra) · [core-gitops](https://github.com/qorgh529/core-gitops)
> - 이 사본에서는 GitHub Actions를 꺼 두었습니다. 워크플로 파일은 팀 레포에서 쓰던 그대로입니다.

## 프로젝트 요약

VetCore는 희귀질환 반려동물 진료 예약 플랫폼입니다. [Spring PetClinic](https://github.com/spring-projects/spring-petclinic)을 바탕으로 예약 기능을 더했고, 이 레포에는 애플리케이션 코드와 이미지 빌드 설정이 있습니다.

- **구성**: web(Nginx) + was(Spring Boot), Gradle 빌드
- **예약 동시성**: UNIQUE 키와 조건부 UPDATE로 정원 초과와 중복 예약을 막습니다. 20석을 100명이 동시에 예약한 시험에서 초과·중복 0건이었습니다.
- **CI**: GitHub Actions에서 한 번 빌드한 이미지를 ECR과 Artifact Registry에 같은 커밋 태그로 push하고, gitops 레포에 태그 갱신 PR을 만듭니다. 인증은 keyless(OIDC·WIF)입니다. ([ci.yml](.github/workflows/ci.yml))
- **실행 환경**: AWS 서울(EKS)이 Primary, GCP 서울(GKE)이 Pilot Light DR입니다.

아래는 팀 README 내용입니다. 원본 Spring PetClinic 문서를 바탕으로 하며, 현재 코드(Gradle, `docker/` 이미지 빌드)와 다른 설명은 고쳤습니다. 빌드 배지와 Gitpod·Codespaces 링크는 원본 Spring PetClinic의 것입니다.

---

# Spring PetClinic Sample Application [![Build Status](https://github.com/spring-projects/spring-petclinic/actions/workflows/maven-build.yml/badge.svg)](https://github.com/spring-projects/spring-petclinic/actions/workflows/maven-build.yml)[![Build Status](https://github.com/spring-projects/spring-petclinic/actions/workflows/gradle-build.yml/badge.svg)](https://github.com/spring-projects/spring-petclinic/actions/workflows/gradle-build.yml)

[![Open in Gitpod](https://gitpod.io/button/open-in-gitpod.svg)](https://gitpod.io/#https://github.com/spring-projects/spring-petclinic) [![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://github.com/codespaces/new?hide_repo_select=true&ref=main&repo=7517918)

## Understanding the Spring Petclinic application with a few diagrams

See the presentation here:  
[Spring Petclinic Sample Application (legacy slides)](https://speakerdeck.com/michaelisvy/spring-petclinic-sample-application?slide=20)

> **Note:** These slides refer to a legacy, pre–Spring Boot version of Petclinic and may not reflect the current Spring Boot–based implementation.  
> For up-to-date information, please refer to this repository and its documentation.


## Run Petclinic locally

Spring Petclinic is a [Spring Boot](https://spring.io/guides/gs/spring-boot) application built using [Gradle](https://spring.io/guides/gs/gradle/).
JDK 17 is used for the build (Gradle toolchain), and the application can run with Java 17 or newer.

You first need to clone the project locally:

```bash
git clone https://github.com/qorgh529/core-app.git
cd core-app
```
You can start the application on the command-line as follows:

```bash
./gradlew bootRun
```

You can then access the Petclinic at <http://localhost:8080/>.

<img width="1042" alt="petclinic-screenshot" src="https://cloud.githubusercontent.com/assets/838318/19727082/2aee6d6c-9b8e-11e6-81fe-e889a5ddfded.png">

You can, of course, run Petclinic in your favorite IDE.
See below for more details.

## Building a Container

The WEB (Nginx) and WAS (Spring Boot) images have separate Dockerfiles. Build both from the repository root:

```bash
docker build -f docker/was/Dockerfile -t vetcore/was:local .
docker build -f docker/web/Dockerfile -t vetcore/web:local .
```

## Running the Container Image

```bash
docker run -p 8080:8080 vetcore/was:local
```

## In case you find a bug/suggested improvement for Spring Petclinic

Our issue tracker is available [here](https://github.com/spring-projects/spring-petclinic/issues).

## Database configuration

In its default configuration, Petclinic uses an in-memory database (H2) which
gets populated at startup with data.

A similar setup is provided for MySQL and PostgreSQL if a persistent database configuration is needed. Note that whenever the database type changes, the app needs to run with a different profile: `spring.profiles.active=mysql` for MySQL or `spring.profiles.active=postgres` for PostgreSQL. See the [Spring Boot documentation](https://docs.spring.io/spring-boot/how-to/properties-and-configuration.html#howto.properties-and-configuration.set-active-spring-profiles) for more detail on how to set the active profile.

With the `mysql` profile, SQL initialization is off by default (`SPRING_SQL_INIT_MODE=never`). Set `SPRING_SQL_INIT_MODE=always` on the first run against an empty database to create the schema and seed data. Actuator listens on port 8081 in this profile.

You can start MySQL or PostgreSQL locally with whatever installer works for your OS or use docker:

```bash
docker run -e MYSQL_USER=petclinic -e MYSQL_PASSWORD=petclinic -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=petclinic -p 3306:3306 mysql:9.7
```

or

```bash
docker run -e POSTGRES_USER=petclinic -e POSTGRES_PASSWORD=petclinic -e POSTGRES_DB=petclinic -p 5432:5432 postgres:18.4
```

Further documentation is provided for [MySQL](src/main/resources/db/mysql/petclinic_db_setup_mysql.txt)
and [PostgreSQL](src/main/resources/db/postgres/petclinic_db_setup_postgres.txt).

Instead of vanilla `docker` you can also use the provided `docker-compose.yml` file to start the database containers. Each one has a service named after the Spring profile:

```bash
docker compose up mysql
```

or

```bash
docker compose up postgres
```

## Test Applications

At development time we recommend you use the test applications set up as `main()` methods in `PetClinicIntegrationTests` (using the default H2 database and also adding Spring Boot Devtools), `MysqlTestApplication` and `PostgresIntegrationTests`. These are set up so that you can run the apps in your IDE to get fast feedback and also run the same classes as integration tests against the respective database. The MySql integration tests use Testcontainers to start the database in a Docker container, and the Postgres tests use Docker Compose to do the same thing.

## Compiling the CSS

There are two stylesheets in `src/main/resources/static/resources/css`, and both are committed, so the application build does not compile CSS.

- `vetcore.css` is generated from `src/main/tailwind` with the Tailwind CLI. See [src/main/tailwind/README.md](src/main/tailwind/README.md) for the command.
- `petclinic.css` was generated from `petclinic.scss` in `src/main/scss`, combined with the [Bootstrap](https://getbootstrap.com/) library. The upstream Maven `css` profile that compiled it is not included in this repository.

## Working with Petclinic in your IDE

### Prerequisites

The following items should be installed in your system:

- JDK 17 (full JDK, not a JRE)
- [Git command line tool](https://help.github.com/articles/set-up-git)
- Your preferred IDE
  - Eclipse with Gradle support (Buildship)
  - [Spring Tools Suite](https://spring.io/tools) (STS)
  - [IntelliJ IDEA](https://www.jetbrains.com/idea/)
  - [VS Code](https://code.visualstudio.com)

### Steps

1. On the command line run:

    ```bash
    git clone https://github.com/qorgh529/core-app.git
    ```

1. Inside Eclipse or STS:

    Open the project via `File -> Import -> Gradle -> Existing Gradle Project`, then select the root directory of the cloned repo. Run the application's main method by right-clicking on `PetClinicApplication` and choosing `Run As -> Java Application`.

1. Inside IntelliJ IDEA:

    In the main menu, choose `File -> Open` and select [build.gradle](build.gradle). Click on the `Open` button. Run the application by right-clicking on the `PetClinicApplication` main class and choosing `Run 'PetClinicApplication'`.

1. Navigate to the Petclinic

    Visit [http://localhost:8080](http://localhost:8080) in your browser.

## Looking for something in particular?

|Spring Boot Configuration | Class or Java property files  |
|--------------------------|---|
|The Main Class | [PetClinicApplication](src/main/java/org/springframework/samples/petclinic/PetClinicApplication.java) |
|Properties Files | [application.properties](src/main/resources) |
|Caching | [CacheConfiguration](src/main/java/org/springframework/samples/petclinic/system/CacheConfiguration.java) |

## Interesting Spring Petclinic branches and forks

The Spring Petclinic "main" branch in the [spring-projects](https://github.com/spring-projects/spring-petclinic)
GitHub org is the "canonical" implementation based on Spring Boot and Thymeleaf. There are
[quite a few forks](https://spring-petclinic.github.io/docs/forks.html) in the GitHub org
[spring-petclinic](https://github.com/spring-petclinic). If you are interested in using a different technology stack to implement the Pet Clinic, please join the community there.

## Interaction with other open-source projects

One of the best parts about working on the Spring Petclinic application is that we have the opportunity to work in direct contact with many Open Source projects. We found bugs/suggested improvements on various topics such as Spring, Spring Data, Bean Validation and even Eclipse! In many cases, they've been fixed/implemented in just a few days.
Here is a list of them:

| Name | Issue |
|------|-------|
| Spring JDBC: simplify usage of NamedParameterJdbcTemplate | [SPR-10256](https://github.com/spring-projects/spring-framework/issues/14889) and [SPR-10257](https://github.com/spring-projects/spring-framework/issues/14890) |
| Bean Validation / Hibernate Validator: simplify Maven dependencies and backward compatibility |[HV-790](https://hibernate.atlassian.net/browse/HV-790) and [HV-792](https://hibernate.atlassian.net/browse/HV-792) |
| Spring Data: provide more flexibility when working with JPQL queries | [DATAJPA-292](https://github.com/spring-projects/spring-data-jpa/issues/704) |

## Contributing

The [issue tracker](https://github.com/spring-projects/spring-petclinic/issues) is the preferred channel for bug reports, feature requests and submitting pull requests.

For pull requests, editor preferences are available in the [editor config](.editorconfig) for easy use in common text editors. Read more and download plugins at <https://editorconfig.org>. All commits must include a __Signed-off-by__ trailer at the end of each commit message to indicate that the contributor agrees to the Developer Certificate of Origin.
For additional details, please refer to the blog post [Hello DCO, Goodbye CLA: Simplifying Contributions to Spring](https://spring.io/blog/2025/01/06/hello-dco-goodbye-cla-simplifying-contributions-to-spring).

## License

The Spring PetClinic sample application is released under version 2.0 of the [Apache License](https://www.apache.org/licenses/LICENSE-2.0). See [LICENSE.txt](LICENSE.txt).

### 메일 설정

신규 회원의 아이디는 25자 이하의 이메일이며 가입 후 인증 링크를 열어야 로그인할 수 있습니다. 기존 고객 계정 중 이메일 상태 행이 없는 계정과 직원 계정은 인증 없이 로그인합니다. 인증 메일 재요청은 로그인 화면에서 할 수 있습니다.

메일은 기본적으로 꺼져 있으며 꺼진 상태에서 대기 행은 `SKIPPED`로 처리됩니다. 실제 발송을 사용할 때는 외부 시크릿 관리로 Gmail SMTP 계정과 앱 비밀번호를 공급하고, 공개 서비스 도메인을 링크 기준 주소로 지정합니다.

| 환경 변수 | 설명 |
| --- | --- |
| `MAIL_USERNAME` | Gmail 발송 계정 |
| `MAIL_PASSWORD` | 해당 계정의 앱 비밀번호 |
| `VETCORE_MAIL_ENABLED` | 발송 사용 여부 (`true`일 때 계정과 비밀번호 필수, 기본 `false`) |
| `VETCORE_MAIL_BASE_URL` | 메일 링크에 쓸 공개 기준 URL (기본 `http://localhost:8080`) |
| `VETCORE_MAIL_DOMAIN` | Message-ID와 SMTP EHLO 도메인 (선택, 비우면 기준 URL 호스트) |

중복 가입의 SQL 오류 메시지에 이메일이 노출되지 않도록 Hibernate JDBC 오류 로거의 WARN을 억제하므로 다른 JDBC WARN도 출력되지 않습니다.

도메인을 바꿀 위치와 순서는 [서비스 도메인 변경 절차](docs/operations/domain-change.md)를 참고합니다.

SMTP는 Gmail 587 포트와 STARTTLS를 사용합니다. 실제 발송과 AWS·GCP에서 해당 포트의 아웃바운드 연결, 스팸 분류는 별도 검증이 필요합니다. 로드밸런서와 프록시는 인증·재설정 링크의 쿼리 문자열을 로그에 남기지 않도록 설정해야 합니다.
