---
id: "001"
status: approved
specs: [repo-ci]
clarify: approved
---

# 001 common-ci의 검사와 훅 적용

## 요약

이 레포의 PR과 main 브랜치를 common-ci의 lint, 보안 검사, 결과 집계 액션으로 검사하고, 개발용 pre-commit 설정에 common-ci의 훅을 추가합니다. 안정 Release를 발행하면 common-ci의 move-tags 워크플로로 이동 태그를 갱신합니다.

## 배경과 이유

이 레포에는 PR이나 커밋을 검사하는 수단이 없습니다. 아직 제공하는 부품도 없지만, 앞으로 추가할 workflow와 composite action, 셸 스크립트는 릴리스하면 소비 레포의 공개 계약이 됩니다. 첫 부품을 추가하기 전에 검사를 마련해야 첫 PR부터 결함과 취약한 설정을 찾을 수 있습니다.

common-ci v1.0.0의 도구로 현재 main(`c73aa8b`)을 검사한 결과는 다음과 같습니다.

| 검사 | 결과 |
| --- | --- |
| lint 훅 여섯 개 | 위반 없음. yamllint와 typos만 실행되고, 나머지 네 개는 대상 파일이 없어 건너뜀 |
| zizmor | 발견 항목 한 건: Dependabot 설정에 대기 기간(cooldown) 없음 |
| poutine | 발견 항목 없음 |

common-ci의 부품이 이 레포에 쓸모가 있는지 검토한 결과는 다음과 같습니다.

| 부품 | 적용 | 이유 |
| --- | --- | --- |
| lint 액션 | 적용 | 지금은 YAML과 문서를 검사하고, 첫 부품부터 워크플로, 액션 정의, 셸 스크립트를 검사합니다. |
| security-scan 액션 | 적용 | 이 변경으로 추가하는 워크플로가 바로 검사 대상이 되고, 현재 설정에도 발견 항목이 있습니다. |
| check-needs 액션 | 적용 | required status check를 job 하나로 유지하므로, 부품 테스트 job을 추가해도 ruleset을 고치지 않습니다. |
| lint 훅 여섯 개, gitleaks 훅 | 적용 | CI에서 실패할 위반을 커밋할 때 찾습니다. 시크릿 검사는 CI에 없으므로 훅으로만 받을 수 있습니다. |
| move-tags 워크플로 | 적용 | README가 이동 태그 제공을 약속합니다. 고정 태그를 붙이는 커밋에 호출 워크플로가 있어야 하므로 첫 릴리스 전에 추가합니다. |
| setup-mise, pr-comment, notify-discord 액션 | 제외 | 도구를 실행하거나, PR에 코멘트를 남기거나, 알림을 보내는 워크플로가 없습니다. |

CI는 common-ci의 이동 태그를 참조하여 새 검사 기준을 자동으로 받지만, pre-commit 훅은 고정 태그를 사용합니다. 훅의 버전을 올리지 않으면 로컬에서 통과한 커밋이 CI에서 실패할 수 있습니다.

## 대상 요구사항

| 기능 | ID | 구분 | 내용 |
| --- | --- | --- | --- |
| repo-ci | FR-1 | 추가 | PR에서 lint와 보안 검사 실행 |
| repo-ci | FR-2 | 추가 | 집계 job의 판정 |
| repo-ci | FR-3 | 추가 | 같은 PR의 이전 실행 취소 |
| repo-ci | FR-4 | 추가 | 쓰기 권한이 없는 PR의 처리 |
| repo-ci | FR-5 | 추가 | main 반영 시 보안 검사 |
| repo-ci | FR-6 | 추가 | main의 주간 보안 검사 |
| repo-ci | FR-7 | 추가 | 개발용 훅 |
| repo-ci | FR-8 | 추가 | 액션 자동 갱신의 대기 기간 |
| repo-ci | FR-9 | 추가 | 개발용 훅 버전의 자동 갱신 |
| repo-ci | FR-10 | 추가 | 안정 Release 발행 시 이동 태그 갱신 |
| repo-ci | FR-11 | 추가 | 이동 태그 쓰기에 전용 App 사용 |
| repo-ci | NFR-1 | 추가 | job별 최소 권한 |
| repo-ci | NFR-2 | 추가 | 개발용 훅의 지원 환경 |
| repo-ci | AC-1 | 추가 | 정상 PR 검수 |
| repo-ci | AC-2 | 추가 | 집계 대상과 실패 판정 검수 |
| repo-ci | AC-3 | 추가 | lint 위반 검수 |
| repo-ci | AC-4 | 추가 | 이전 실행 취소 검수 |
| repo-ci | AC-5 | 추가 | Dependabot PR 검수 |
| repo-ci | AC-6 | 추가 | main 반영 시 보안 검사 검수 |
| repo-ci | AC-7 | 추가 | 주간 보안 검사 검수 |
| repo-ci | AC-8 | 추가 | 개발용 훅 검수 |
| repo-ci | AC-9 | 추가 | 자동 갱신 검수 |
| repo-ci | AC-10 | 추가 | 최소 권한 검수 |
| repo-ci | AC-11 | 추가 | 이동 태그 갱신 검수 |
| repo-ci | AC-12 | 추가 | 이동 태그 갱신 워크플로의 설정 검수 |

## 범위에서 제외하는 것

- **GitHub App 자격 증명 등록**: 이 레포에는 App의 Client ID와 개인 키가 등록되어 있지 않습니다. 레포 관리자가 첫 릴리스 전에 App을 이 레포에 설치하고 두 값을 등록해야 합니다. 이동 태그 ruleset의 bypass 목록에는 common-ci와 같은 App이 이미 있습니다.
- **첫 릴리스 발행**: 이 변경에서는 Release를 발행하지 않으므로, 이동 태그가 실제로 갱신되는지는 첫 릴리스에서 확인합니다.
- **부품 테스트**: 테스트할 부품이 없습니다. 첫 부품을 추가하는 변경에서 테스트 job을 만들고 집계 대상에 넣습니다.
- **lint 예외**: 현재 확인된 오탐이 없습니다. `$/` 참조에 대한 actionlint의 오탐은 이 형식을 처음 사용하는 변경에서 제외합니다.
- **ruleset**: 집계 job을 required status check로 지정하는 작업은 이 변경을 main에 반영한 뒤 별도로 합니다. 그전까지는 집계 job이 실패해도 merge가 막히지 않습니다.
- **발견 항목으로 merge 차단**: 보안 발견 항목만으로는 PR 게이트가 실패하지 않습니다.
- **템플릿 레포(ci-template)**: 같은 설정을 템플릿에 넣는 작업은 다루지 않습니다.

## clarify

모호한 점이 없었습니다.

## 의사결정
