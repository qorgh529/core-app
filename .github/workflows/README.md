# GitHub Actions 워크플로 (`.github/workflows/`)

| 파일 | 역할 | 트리거 | 비고 |
| :--- | :--- | :--- | :--- |
| `ci.yml` | **VetCore 실제 CI/CD.** Maven 빌드·테스트 → Buildpacks 이미지 1회 빌드 → ECR + GCP Artifact Registry 동시 푸시 → GitOps 오버레이 `newTag` 갱신 | PR(main), push(main), 수동 실행 | PR은 빌드·테스트만. 태그는 `sha-<7자리>` 불변 태그 |
| `maven-build.yml` | 원본 PetClinic Maven 빌드 검증 (`./mvnw -B verify`) | PR/push(main) | 배포 없음. `ci.yml`의 `build-and-test`와 역할 중복 |
| `gradle-build.yml` | 원본 PetClinic Gradle 빌드 검증 (`./gradlew build`) | PR/push(main) | 배포 없음. Gradle 경로 유지 확인용 |
| `deploy-and-test-cluster.yml` | 원본 PetClinic `k8s/` 샘플 매니페스트를 Kind 클러스터에 배포해 Pod Ready 확인 | `k8s/**` 변경 시 PR/push(main) | VetCore 운영 배포와 무관 |

## `ci.yml` 배포 흐름

1. `build-and-test` — 모든 트리거에서 실행. 실패하면 이후 단계 중단.
2. `build-and-dual-push` — push/수동 실행만. AWS는 OIDC, GCP는 WIF로 키 없이 인증. 변수가 없는 클라우드는 건너뜀.
3. `update-gitops-tag` — ECR 푸시 성공 시에만 실행. `aws-dev`는 GitOps `main`에 직접 커밋, `aws-prod`는 PR 생성 후 사람 승인 → Argo CD 동기화.

## 필요한 설정 (값은 저장소에 커밋하지 않음)

- Variables: `AWS_CI_PUSH_ROLE_ARN`, `GCP_WIF_PROVIDER`, `GCP_CI_PUSH_SA_EMAIL`, `GCP_AR_REGISTRY`, `GITOPS_REPO`
- Secret: `GITOPS_TOKEN` (GitOps 저장소 쓰기용 fine-grained PAT)

자세한 설명은 상위 [`app/README.md`](../../README.md)의 "컨테이너 빌드 및 CI/CD 흐름"을 참고하세요.

## 수정 시 주의

- `if:` 조건에서 `secrets.*`를 직접 참조하지 마세요(평가되지 않음). 필요하면 `env`로 받아 셸에서 검사합니다.
- 이미지 태그에 `latest`를 쓰지 마세요. 배포 추적·롤백이 불가능해집니다.
