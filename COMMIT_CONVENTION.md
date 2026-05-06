# Commit Convention

## 형식

```
[project name]:type1:type2:...: subject
```

## 구성 요소

| 요소 | 설명 |
|------|------|
| `[project name]` | 프로젝트 또는 모듈 이름 (예: `[git-agent]`) |
| `type` | 변경 유형 (하나 이상 콜론으로 구분하여 나열) |
| `subject` | 변경 내용을 간결하게 설명하는 문장 |

## 타입 목록

| 타입 | 설명 |
|------|------|
| `feat` | 새로운 기능 추가 |
| `fix` | 버그 수정 |
| `docs` | 문서 수정 |
| `style` | 코드 포맷팅, 세미콜론 누락 등 (기능 변경 없음) |
| `refactor` | 리팩토링 (기능 변경 없음) |
| `test` | 테스트 코드 추가 또는 수정 |
| `chore` | 빌드, 패키지 설정 등 기타 변경 |

## 작성 규칙

- `subject`는 명령문 형태로 작성 (예: `add`, `fix`, `update`)
- `subject`는 마침표로 끝내지 않음
- 타입이 여러 개일 경우 콜론(`:`)으로 구분하여 나열

## 예시

```
[git-agent]:feat: add user login feature
[git-agent]:fix: resolve null pointer exception
[git-agent]:feat:docs: add search API and update API docs
[git-agent]:refactor:style: clean up auth module formatting
[git-agent]:chore: update dependencies
```
