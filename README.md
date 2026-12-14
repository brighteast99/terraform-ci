# terraform-ci

Terraform 레포들이 재사용하는 GitHub Actions 부품(composite action, reusable workflow, pre-commit hook)을 제공합니다.
도메인과 무관한 공통 부품은 [common-ci](https://github.com/brighteast99/common-ci)에 있으며, 이 레포의 부품은 common-ci의 부품을 기반으로 동작합니다.

## 사용

```yaml
# composite action (step 단위)
steps:
  - uses: brighteast99/terraform-ci/actions/<name>@v1

# reusable workflow (job 단위)
jobs:
  example:
    uses: brighteast99/terraform-ci/.github/workflows/<name>.yml@v1
```

```yaml
# pre-commit hook (.pre-commit-config.yaml)
repos:
  - repo: https://github.com/brighteast99/terraform-ci
    rev: v1.0.0
    hooks:
      - id: <hook-id>
```

## 버전

[SemVer](https://semver.org/)를 따르며, 릴리스마다 다음 태그를 제공합니다.

- `vX.Y.Z`: 릴리스별 고정 태그
- `vX.Y`: 해당 minor 버전의 최신 patch를 가리키는 이동 태그
- `vX`: 해당 major 버전의 최신 릴리스를 가리키는 이동 태그

## 카탈로그

### Composite actions

| 이름 | 설명 |
| ---- | ---- |

### Reusable workflows

| 이름 | 설명 |
| ---- | ---- |

### Pre-commit hooks

| 이름 | 설명 |
| ---- | ---- |

## 라이선스

[MIT](LICENSE)
