# ci-template

`*-ci` 레포(예: `terraform-ci`)를 만들 때 시작점으로 쓰는 GitHub 템플릿 레포입니다.
[common-ci](https://github.com/brighteast99/common-ci)와 같은 디렉터리 구성, 레포 설정, 문서 관례를 담고 있고, 도메인별 내용은 자리표시로 남겨 두었습니다.

## 템플릿으로 레포를 만든 뒤 할 일

1. 이 README의 제목과 소개를 새 레포에 맞게 고치고, 이 절을 삭제합니다.
2. `AGENTS.md`의 "목적" 절에서 `<domain>`을 실제 도메인으로 바꿉니다.
3. 레포 설정을 common-ci와 맞춥니다: squash merge만 허용, 병합 후 브랜치 자동 삭제, Wiki와 Projects 비활성화.
4. 이동 태그를 쓰려면 common-ci의 [move-tags](https://github.com/brighteast99/common-ci/blob/main/.github/workflows/README.md#move-tags) 매뉴얼에 따라 `.github/workflows/release.yml`을 추가하고, GitHub App과 변수, 시크릿을 준비합니다.

<!-- 아래부터는 새 레포의 README 뼈대입니다. -->

## 사용

```yaml
# composite action (step 단위)
steps:
  - uses: brighteast99/<repo>/actions/<name>@v1

# reusable workflow (job 단위)
jobs:
  example:
    uses: brighteast99/<repo>/.github/workflows/<name>.yml@v1
```

```yaml
# pre-commit hook (.pre-commit-config.yaml)
repos:
  - repo: https://github.com/brighteast99/<repo>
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
