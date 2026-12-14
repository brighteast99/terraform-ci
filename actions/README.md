# Composite actions

공개 composite action은 `actions/<name>/` 디렉터리에 하나씩 두고, 호출 저장소의 job에서 step 단위로 사용합니다.
여러 reusable workflow가 공유하는 내부 액션은 `actions/internal/<name>/`에 둡니다.

각 공개 액션의 디렉터리에는 `action.yml`과 매뉴얼인 `README.md`를 함께 둡니다. 매뉴얼은 다음 형식을 따릅니다.

```markdown
# <name>

<액션이 하는 일을 한두 문장으로 설명합니다.>

## 사용 예시

## 입력

| 이름 | 필수 | 기본값 | 설명 |
| ---- | ---- | ------ | ---- |

## 출력

| 이름 | 설명 |
| ---- | ---- |

## 필요한 권한
```
