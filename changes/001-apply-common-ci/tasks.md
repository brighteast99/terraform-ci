---
id: "001"
plan: ./plan.md
status: done
analyze: passed
---

# 001 common-ci의 검사와 훅 적용 작업 목록

T-7을 제외한 작업은 로컬에서 끝낼 수 있습니다. T-7은 push와 PR 생성이 필요하므로 실행하기 전에 승인을 받습니다.

- [x] T-1 (D-1): PR 게이트 워크플로를 작성합니다.
  - 대상 파일: `.github/workflows/pr-gate.yml`
  - 완료 조건: 트리거, job 세 개, job별 권한, `concurrency`가 plan D-1과 같습니다.
  - 검증 방법:
    - 검사 결과를 조합한 결과 맵을 common-ci v1.0.0의 `check-needs` 본체에 넘기면, 두 검사가 모두 성공한 경우만 통과합니다(repo-ci AC-2).
    - `concurrency` 설정이 common-ci v1.0.0의 게이트와 같습니다(repo-ci AC-4).
  - 선행 작업: 없음
- [x] T-2 (D-2): main의 보안 검사 워크플로를 작성합니다.
  - 대상 파일: `.github/workflows/security-scan.yml`
  - 완료 조건: main의 `push`와 매주 월요일 00:37 UTC의 `schedule`로 실행되고, job의 step과 권한이 게이트의 `security-scan` job과 같습니다.
  - 검증 방법: 두 파일의 `security-scan` job을 비교하고, 일정을 plan D-2와 대조합니다(repo-ci AC-6, AC-7의 설정).
  - 선행 작업: T-1
- [x] T-3 (D-3): 이동 태그 갱신 워크플로를 작성합니다.
  - 대상 파일: `.github/workflows/release.yml`
  - 완료 조건: 트리거, 전달하는 변수와 시크릿, 권한이 plan D-3과 같습니다.
  - 검증 방법: 파일을 plan D-3과 대조하고, 호출하는 워크플로의 입력과 시크릿 이름을 common-ci v1.0.0의 정의와 대조합니다(repo-ci AC-12).
  - 선행 작업: 없음
- [x] T-4 (D-4): 개발용 훅을 설정합니다.
  - 대상 파일: `.pre-commit-config.yaml`
  - 완료 조건: common-ci `v1.0.0`의 훅 일곱 개를 재정의 없이 사용합니다.
  - 검증 방법: Linux의 임시 사본에 훅을 설치하고 전체 파일을 검사하면 통과합니다. warning 수준의 문제가 있는 스크립트와 가짜 시크릿이 있는 파일을 각각 커밋하면 커밋이 중단됩니다(repo-ci AC-8).
  - 선행 작업: T-1, T-2, T-3
- [x] T-5 (D-5): 자동 갱신을 설정합니다.
  - 대상 파일: `.github/dependabot.yml`
  - 완료 조건: `github-actions`와 `pre-commit` 항목에 `cooldown.default-days: 7`이 있습니다.
  - 검증 방법: `scripts/security-scan/scan.sh`에서 대기 기간에 대한 발견 항목이 없습니다(repo-ci AC-9의 설정).
  - 선행 작업: T-4
- [x] T-6 (D-6): 문서를 갱신하고 레포 전체를 로컬에서 검사합니다.
  - 대상 파일: `AGENTS.md`
  - 완료 조건: `AGENTS.md`에 plan D-6의 표, 이 레포의 액션·워크플로·훅을 검증하는 테스트 job을 추가할 때의 규칙, 훅 설치 안내가 있고, 레포 전체의 검사가 통과합니다.
  - 검증 방법:
    - common-ci v1.0.0의 `scripts/lint/all.sh`가 통과합니다. 임시 사본에 존재하지 않는 `concurrency` 키, 셸 스크립트의 warning, 영어 오타를 각각 넣으면 실패합니다(repo-ci AC-3).
    - `scripts/security-scan/scan.sh`에 권한에 대한 발견 항목이 없고, 게이트에서 쓰기 권한이 있는 job은 `security-scan`과 `pr-gate`뿐입니다(repo-ci AC-10).
  - 선행 작업: T-1, T-2, T-3, T-4, T-5
- [x] T-7 (D-1): GitHub 호스트 러너에서 게이트를 확인합니다.
  - 대상: 이 변경의 PR
  - 완료 조건: PR에서 `lint`, `security-scan`, `pr-gate` job이 성공합니다.
  - 검증 방법: 이 변경의 PR 실행 결과를 확인합니다(repo-ci AC-1). push와 PR 생성은 실행하기 전에 각각 승인을 받습니다.
  - 선행 작업: T-6

## 반영 후 확인

다음 AC는 기본 브랜치의 워크플로, Dependabot, Release에 의존하므로 merge 전에 확인할 수 없습니다. 확인한 결과는 이 변경의 PR에 코멘트로 남깁니다.

| AC | 확인할 내용 |
| --- | --- |
| repo-ci AC-5 | Dependabot이 이 레포에 여는 첫 PR에서 집계 job이 성공합니다. |
| repo-ci AC-6 | main 반영으로 보안 검사가 실행되고, code scanning에 main 분석이 생성됩니다. |
| repo-ci AC-7 | 첫 월요일의 `schedule` 실행이 main을 검사합니다. |
| repo-ci AC-9 | common-ci의 다음 릴리스 뒤에 열리는 PR이 훅의 버전을 고정 태그로 올립니다. |
| repo-ci AC-11 | 첫 안정 Release를 발행한 뒤 이동 태그가 고정 태그와 같은 커밋을 가리킵니다. |

## analyze 결과

| 점검 | 결과 | 내용 |
| --- | --- | --- |
| 추적 | 통과 | FR-1~FR-11과 NFR-1, NFR-2가 D-1~D-5와 T-1~T-6으로 이어집니다. AC-1~AC-4, AC-8, AC-10, AC-12는 T-1, T-3, T-4, T-6, T-7에서, AC-5~AC-7, AC-9, AC-11은 "반영 후 확인"에서 검증합니다. AC-6, AC-7, AC-9의 설정은 T-2와 T-5에서도 확인합니다. |
| 모순 | 통과 | 트리거, 권한, 참조 버전, 대기 기간, 검증 시점이 문서 사이에서 일치합니다. |
| 요구사항 충돌 | 통과 | 이전 실행을 취소하는 FR-3은 PR 게이트에만, 커밋마다 검사하는 FR-5는 main에만 적용됩니다. |
| 용어 | 통과 | `security-scan`은 두 워크플로에서 같은 검사를 하는 job의 이름이고, main의 검사는 워크플로 파일 이름으로 구분합니다. |
| 남은 결정 | 통과 | 미결이나 보류 상태인 항목이 없습니다. |
| 범위 | 통과 | 모든 작업에 plan의 근거가 있습니다. |

### 발견한 문제

없습니다.

### 참고

- AC-4는 실행이 취소되는 것을 요구하지만, plan에 따라 설정을 대조하는 데까지만 확인합니다. 실제 취소는 PR에 커밋을 연달아 push하는 일이 생길 때 확인할 수 있습니다.

## 검수 결과

로컬 검사는 Linux에서 common-ci v1.0.0의 스크립트로 실행했습니다.

| AC | 결과 | 근거 |
| --- | --- | --- |
| repo-ci AC-1 | 통과 | 이 변경의 PR에서 `lint`, `security-scan`, `pr-gate` job이 성공하고 code scanning 알림이 없음 |
| repo-ci AC-2 | 통과 | `pr-gate` job의 `needs`는 `[lint, security-scan]`이고 허용 목록이 없음. 결과 맵 일곱 개를 `check-needs` 본체로 판정하여 두 검사가 모두 `success`일 때만 통과하고, `failure`, `cancelled`, `skipped`가 하나라도 있으면 실패 |
| repo-ci AC-3 | 통과 | `scripts/lint/all.sh`가 존재하지 않는 `concurrency` 키, SC2034(warning), 영어 오타를 각각 보고하고 실패. 위반을 넣지 않은 상태에서는 통과 |
| repo-ci AC-4 | 설정만 확인 | `concurrency` 설정이 common-ci의 게이트와 같음. 이 레포에서 실행이 취소되는 것은 미확인 |
| repo-ci AC-5 | 반영 후 확인 | "반영 후 확인" 절 참고 |
| repo-ci AC-6 | 반영 후 확인 | "반영 후 확인" 절 참고 |
| repo-ci AC-7 | 반영 후 확인 | 매주 월요일 00:37 UTC의 일정이 있음. 실행 결과는 "반영 후 확인" 절 참고 |
| repo-ci AC-8 | 통과 | 임시 사본에 훅을 설치하고 전체 파일을 검사하여 통과. SC2034(warning)가 있는 스크립트와 GitHub 토큰 형식의 가짜 시크릿이 있는 파일은 커밋이 중단되고, 정상 문서는 커밋됨. macOS와 Windows는 미확인 |
| repo-ci AC-9 | 설정 통과, 반영 후 확인 | `github-actions`와 `pre-commit` 항목이 있고, `scripts/security-scan/scan.sh`에서 대기 기간에 대한 발견 항목 없음. 갱신 PR은 "반영 후 확인" 절 참고 |
| repo-ci AC-10 | 통과 | `scripts/security-scan/scan.sh`에서 zizmor와 poutine의 발견 항목 0건. 게이트에서 쓰기 권한이 있는 job은 `security-scan`과 `pr-gate`뿐임 |
| repo-ci AC-11 | 반영 후 확인 | "반영 후 확인" 절 참고 |
| repo-ci AC-12 | 통과 | 트리거는 `release`의 `released`뿐이고 최상위 권한은 `permissions: {}`. 전달하는 입력과 시크릿 이름이 common-ci v1.0.0의 `move-tags.yml` 정의와 같음 |
