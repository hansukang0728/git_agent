# Commit Convention

## 기본 형식

```
[type]([<scope>]): <subject>

[body]

[footer]
```

---

## Type 종류

| Type | 설명 |
|------|------|
| `feat` | 새로운 기능 추가 |
| `fix` | 버그 수정 |
| `docs` | 문서 추가 / 수정 |
| `style` | 코드 포맷팅, 세미콜론 누락 등 (기능 변경 없음) |
| `refactor` | 코드 리팩토링 (기능 변경 없음) |
| `test` | 테스트 코드 추가 / 수정 |
| `chore` | 빌드 설정, 패키지 업데이트 등 기타 변경 |
| `revert` | 이전 커밋 되돌리기 |

---

## 규칙

1. **subject**는 50자 이내로 작성한다.
2. **subject** 첫 글자는 소문자로 시작한다.
3. **subject** 끝에 마침표(`.`)를 붙이지 않는다.
4. **body**는 선택 사항이며, 72자 이내로 작성한다.
5. **body**에는 변경 이유와 이전 동작과의 차이점을 작성한다.
6. **footer**는 선택 사항이며, 관련 이슈 번호를 참조한다.

---

## 예시

```
feat(auth): add login with google oauth

구글 소셜 로그인 기능을 추가합니다.
기존 이메일 로그인과 병행하여 사용 가능합니다.

Closes #42
```

```
fix(api): handle null response from user endpoint
```

```
docs: add commit convention guide
```

---

## Scope (선택 사항)

변경 범위를 나타내며, 프로젝트에 맞게 자유롭게 정의합니다.

예시: `auth`, `api`, `ui`, `db`, `config`
