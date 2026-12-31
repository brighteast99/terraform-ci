---
id: "001"
change: ./change.md
status: approved
---

# 001 common-ci의 검사와 훅 적용 구현 계획

## 접근 방식

common-ci의 [PR 게이트 예시](https://github.com/brighteast99/common-ci/blob/v1.0.0/actions/check-needs/README.md#사용-예시)를 따라 `pr-gate.yml`을 조립합니다. 이 워크플로는 lint 액션과 보안 검사 액션을 각각 job으로 실행하고, 마지막 `pr-gate` job이 `check-needs` 액션으로 두 결과를 판정합니다. main의 보안 검사는 `security-scan.yml`이, 이동 태그 갱신은 `release.yml`이 맡습니다.

로컬에서는 `.pre-commit-config.yaml`이 common-ci의 고정 태그에서 훅을 가져옵니다. Dependabot이 액션과 훅의 버전을 함께 갱신합니다. 이 레포에는 스크립트나 테스트 코드를 추가하지 않습니다.

## 설계 항목

### D-1: PR 게이트 워크플로 (FR-1, FR-2, FR-3, FR-4, NFR-1)

- `.github/workflows/pr-gate.yml`의 트리거는 필터가 없는 `pull_request`입니다. 경로 필터를 두면 필터에 걸린 PR에서 집계 job이 결과를 보고하지 않습니다.
- 워크플로 최상위에는 `permissions: {}`를 지정하고, job 구성은 다음과 같습니다.

  | job | 실행 내용 | 권한 |
  | --- | --- | --- |
  | `lint` | 체크아웃 후 `brighteast99/common-ci/actions/lint@v1` | `contents: read` |
  | `security-scan` | 체크아웃 후 `brighteast99/common-ci/actions/security-scan@v1` | `contents: read`, `security-events: write` |
  | `pr-gate` | `if: always()`, `brighteast99/common-ci/actions/check-needs@v1`에 `toJSON(needs)` 전달 | `pull-requests: write` |

- 체크아웃에는 `actions/checkout@v7`을 사용하고 `persist-credentials: false`를 지정합니다.
- `pr-gate` job에는 `allowed-skips`와 `allowed-failures`를 지정하지 않습니다. 건너뛸 수 있는 job이 없으므로 `success`가 아닌 결과는 모두 실패로 판정합니다.
- `concurrency` 그룹은 `${{ github.workflow }}-${{ github.event.pull_request.number }}`이고 `cancel-in-progress: true`입니다.
- 쓰기 권한이 없는 PR에서 보안 검사 액션은 업로드 대신 annotation을 남기고, `check-needs`는 코멘트를 남기지 못해도 판정 결과를 바꾸지 않습니다. 게이트에 별도의 분기를 두지 않습니다.

### D-2: main의 보안 검사 (FR-5, FR-6, NFR-1)

- `.github/workflows/security-scan.yml`은 main 브랜치의 `push`와 매주 월요일 00:37 UTC의 `schedule`로 실행합니다. 매시 정각에는 GitHub의 부하가 몰려 실행이 지연되기 쉬우므로 정각을 피합니다.
- job은 게이트의 `security-scan` job과 같은 step과 권한을 사용합니다.
- `concurrency`를 두지 않습니다. 커밋마다 분석이 남아야 하므로 이전 실행을 취소하지 않습니다.

### D-3: 이동 태그 갱신 (FR-10, FR-11, NFR-1)

- `.github/workflows/release.yml`은 `release` 이벤트의 `released` 작업 유형에서만 실행하고, `brighteast99/common-ci/.github/workflows/move-tags.yml@v1`을 호출합니다. 이 작업 유형은 사전 릴리스를 발행할 때는 발생하지 않습니다.
- App의 Client ID는 변수 `RELEASE_APP_CLIENT_ID`로, 개인 키는 시크릿 `RELEASE_APP_PRIVATE_KEY`로 전달합니다. common-ci와 같은 이름입니다.
- 최상위에 `permissions: {}`를 지정합니다. 태그는 App 토큰으로만 쓰므로 job 토큰에는 권한이 필요하지 않습니다.
- `concurrency`를 지정하지 않습니다. 직렬 실행은 호출하는 워크플로가 보장하며, 호출 쪽에 지정하면 대기 중인 갱신이 취소될 수 있습니다.

### D-4: 개발용 훅 (FR-7, NFR-2)

- `.pre-commit-config.yaml`이 `https://github.com/brighteast99/common-ci`를 `rev: v1.0.0`으로 참조하고, `yamllint`, `shellcheck`, `actionlint`, `check-github-workflows`, `check-github-actions`, `typos`, `gitleaks` 훅을 사용합니다.
- 훅의 대상 파일과 실행 단계는 common-ci의 정의를 그대로 사용하고 재정의하지 않습니다.

### D-5: 자동 갱신 (FR-8, FR-9)

- `.github/dependabot.yml`의 `github-actions` 항목에 `cooldown.default-days: 7`을 지정합니다. zizmor는 7일보다 짧은 기간을 발견 항목으로 보고합니다. `cooldown`은 보안 업데이트에 적용되지 않습니다.
- 매주 실행하는 `pre-commit` 항목을 추가하고 같은 대기 기간을 지정합니다. Dependabot은 현재 태그와 자릿수가 같은 태그 중에서 새 버전을 고르므로, 이동 태그 `v1`과 `v1.1`이 아니라 고정 태그 `v1.1.0`으로 갱신합니다.

### D-6: 문서

- `AGENTS.md`의 "디렉터리 구성" 절에 "이 레포 전용 CI" 절을 추가하고, D-1부터 D-4까지의 파일과 역할을 표로 적습니다. 부품 테스트를 추가할 때는 테스트 job을 `pr-gate` job의 `needs`에 넣어야 한다는 규칙과, 레포를 클론한 뒤 `pre-commit install`을 실행해야 한다는 안내도 적습니다.
- 추가하는 워크플로와 훅은 소비 레포에 제공하는 부품이 아니므로 `README.md`의 카탈로그와 매뉴얼에 적지 않습니다.

## 기술 선택과 이유

| 결정 | 선택 | 기각한 대안 | 이유 |
| --- | --- | --- | --- |
| PR과 main의 보안 검사 구성 | 워크플로 두 개에 같은 job을 둠 | 두 이벤트를 한 워크플로에서 처리 | 한 워크플로로 합치면 main 실행에서도 집계 job이 돌고, 이전 실행을 취소하는 조건을 이벤트별로 나눠야 합니다. |
| 훅의 새 버전 반영 | Dependabot의 `pre-commit` 항목 | 개발자가 `pre-commit autoupdate`를 직접 실행 | CI는 `@v1`로 새 검사 기준을 바로 적용합니다. 직접 갱신하면 잊기 쉬워 로컬에서 통과한 커밋이 CI에서 실패할 수 있습니다. |
| 집계 job의 도입 시점 | 검사가 두 개인 지금부터 사용 | 두 job을 각각 required status check로 지정하고 나중에 도입 | 부품 테스트 job을 추가할 때 ruleset을 고치지 않아도 됩니다. |

## 검증 방법

| AC | 방법 | 시점 |
| --- | --- | --- |
| AC-1 | 이 변경의 PR에서 `lint`, `security-scan`, `pr-gate` job의 결과를 확인합니다. | PR 생성 후, merge 전 |
| AC-2 | `pr-gate.yml`의 `needs`와 허용 목록을 확인합니다. 게이트와 같은 job 이름으로 만든 결과 맵을 common-ci v1.0.0의 `check-needs` 본체에 넘겨 판정을 확인합니다. | 구현 중 |
| AC-3 | 임시 사본에 위반을 하나씩 추가하고 common-ci v1.0.0의 `scripts/lint/all.sh`를 실행합니다. lint 액션이 실행하는 스크립트입니다. | 구현 중 |
| AC-4 | `concurrency` 설정을 common-ci의 게이트와 대조합니다. 취소되는 실행을 일부러 만들지 않습니다. | 구현 중 |
| AC-5 | Dependabot이 이 레포에 여는 첫 PR에서 집계 job의 결과를 확인합니다. | main 반영 후 |
| AC-6 | main 반영으로 시작된 실행과 code scanning의 main 분석을 확인합니다. | main 반영 후 |
| AC-7 | 워크플로 파일의 일정을 확인하고, 첫 월요일의 `schedule` 실행이 main을 검사했는지 확인합니다. | main 반영 후 |
| AC-8 | Linux의 임시 사본에 훅을 설치하고 전체 파일을 검사합니다. 위반이 있는 스크립트와 가짜 시크릿이 있는 파일을 각각 커밋하여 중단되는지 확인합니다. | 구현 중 |
| AC-9 | 설정에 두 항목이 있는지, `scripts/security-scan/scan.sh`에서 대기 기간에 대한 발견 항목이 없는지 확인합니다. 갱신 PR의 태그 형식은 common-ci의 다음 릴리스 뒤에 확인합니다. | 구현 중, main 반영 후 |
| AC-10 | `scripts/security-scan/scan.sh`의 발견 항목과 워크플로의 권한을 확인합니다. | 구현 중 |
| AC-11 | 첫 안정 Release를 발행한 뒤 이동 태그가 가리키는 커밋을 확인합니다. | 첫 릴리스 |
| AC-12 | `release.yml`의 트리거, 전달하는 값, 권한을 확인합니다. | 구현 중 |

- 닫은 PR과 실행 기록은 지울 수 없으므로, 시험용 PR이나 실패 또는 취소를 유도하는 실행을 만들지 않습니다.
- merge 전에 확인할 수 없는 AC는 `tasks.md`의 검수 결과에 "반영 후 확인"으로 적습니다. 확인한 결과는 이 변경의 PR에 코멘트로 남깁니다.
- 계획한 워크플로 세 개, 훅 설정, Dependabot 설정을 임시 사본에서 미리 검사했습니다. lint 위반과 보안 발견 항목이 없었고, AC-2의 결과 맵 일곱 개도 기대한 대로 판정되었습니다.

## 위험 요소

- **common-ci의 갱신으로 인한 PR 실패**: CI가 `@v1`을 참조하므로 common-ci의 minor 릴리스로 검사 기준이 바뀌면 이 레포의 코드가 그대로여도 `lint` job이 실패할 수 있습니다. 실패로 바로 드러나며, 위반을 고치거나 확인된 오탐을 예외로 등록합니다.
- **자격 증명이 없는 릴리스**: App의 자격 증명을 등록하지 않고 안정 Release를 발행하면 `release.yml`의 실행이 실패하고 이동 태그가 만들어지지 않습니다. 값을 등록하고 실패한 실행을 다시 실행합니다.
- **App의 설치 범위 (미확인)**: common-ci에서 사용하는 App이 이 레포에도 설치되어 있는지 확인하지 못했습니다. 설치되어 있지 않으면 첫 릴리스에서 토큰 발급이 실패합니다.
- **Dependabot의 태그 선택 (미확인)**: 고정 태그를 고르는 동작은 Dependabot의 소스 코드로 확인했고 실제 PR로는 확인하지 못했습니다. 이동 태그로 바꾸는 PR이 열리면 merge하지 않고 `ignore` 규칙을 추가합니다.
- **macOS와 Windows의 훅 동작 (미확인)**: 이 변경에서는 Linux에서만 확인합니다. 훅의 동작은 common-ci가 제공하는 것과 같으므로, 문제가 있으면 common-ci에서 고칩니다.
- **예약 실행의 중단**: GitHub는 활동이 없는 공개 레포의 예약 워크플로를 60일 뒤에 비활성화합니다. main에 커밋이 반영될 때마다 별도로 검사하며, 비활성화되면 Actions 화면에서 다시 활성화합니다.
- **merge 차단 시점**: ruleset에 `pr-gate`를 required status check로 지정하기 전에는 게이트가 실패해도 merge할 수 있습니다. 지정은 이 변경을 반영한 뒤 별도로 합니다.
