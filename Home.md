# BE 래포 규칙

## 1. 문서 목적

이 문서는 Backend Repo의 Git 규칙을 정의한다.

브랜치 전략, 커밋 메시지, Pull Request, 리뷰, 병합 방식은 이 문서를 기준으로 통일한다.

---

## 2. 운영 방식(Trunk-Based Dev with Short-Lived Feature Branches)
### 기본 원칙

- `main` 브랜치를 기준 브랜치로 사용
- 기능 단위로 1. Pull Request 생성 -> 2. 리뷰 -> 3. `main`에 병합한다.
- Frontend와 Backend Repo는 독립적으로 관리
=> 작업 단위를 '작게 유지'하여 충돌(conflict)과 코드 리뷰(review) 부담을 줄인다.

---

## 3. 담당자

| 역할 | 담당자 |
| --- | --- |
| Backend | 박선준 |
| Backend | 박건현 |

### 기본 리뷰 원칙

- 박선준이 작성한 PR은 박건현이 우선 리뷰한다.
- 박건현이 작성한 PR은 박선준이 우선 리뷰한다.
- 작성자는 자신의 PR을 승인하지 않는다.
- 최소 1명의 다른 팀원이 승인한 후 병합한다.
- 승인 후 PR 작성자가 직접 병합하는 것은 허용한다.

---

## 4. 브랜치 구조

| 브랜치 | 용도 | 규칙 |
| --- | --- | --- |
| `main` | 최종 통합 및 배포 기준 브랜치 | 직접 push 금지 |
| `feat/*` | 새 기능 개발 | 기능 1개 단위 |
| `fix/*` | 버그 수정 | 버그 1개 단위 |
| `docs/*` | 문서 및 API 명세 수정 | 문서 변경만 포함 |
| `refactor/*` | 리팩터링 | 동작 변경 없이 구조 개선 |
| `test/*` | 테스트 추가 및 수정 | 테스트 관련 변경만 포함 |
| `chore/*` | 설정 및 기타 작업 | 의존성, 환경 설정 등 |

---

## 5. 브랜치 이름 규칙

### 형식

```text
<type>/<scope>-<name>
```

### 예시

```text
feat/auth-login
feat/project-create
fix/user-validation
refactor/project-service
docs/api-spec-update
test/auth-service
chore/database-config
```

### 규칙

- 브랜치 이름은 영어 소문자와 하이픈(`-`)을 사용한다.
- 한 브랜치에는 한 가지 목적만 담는다.
- Repository 자체가 Backend 전용이므로 `backend` 접두사는 사용하지 않는다.
- 브랜치 이름만 보고 작업 목적을 알 수 있도록 작성한다.

---

## 6. 커밋 메시지 규칙

### 형식

```text
type(scope): subject
```

### 사용 가능한 type

- `feat`
- `fix`
- `docs`
- `refactor`
- `test`
- `chore`

### 규칙

- 커밋 메시지는 영어로 작성한다.
- `subject`는 현재형 동사로 시작한다.
- 문장 끝에 마침표를 붙이지 않는다.
- 한 커밋에는 하나의 목적만 담는다.
- 리팩터링과 기능 추가는 가능한 한 분리한다.
- API 스키마 변경과 문서 변경은 함께 추적 가능하도록 관리한다.

### 예시

```text
feat(auth): implement login api
feat(project): add project creation api
fix(user): prevent duplicate signup
refactor(project): simplify project service
docs(api): update project response schema
```

---

## 7. 커밋 단위 규칙

- 가능한 한 한 커밋에는 한 가지 목적만 담는다.
- 기능 추가와 리팩터링을 한 커밋에 섞지 않는다.
- DB Migration과 관련 코드 변경은 하나의 논리적 작업 단위로 관리한다.
- API 명세 변경은 실제 코드 변경과 불일치하지 않도록 관리한다.
- 의미 없는 중간 커밋은 PR 병합 전 정리한다.

---

## 8. Pull Request 규칙

### 생성 기준

- 기능 또는 수정 작업이 완료되면 PR을 생성한다.
- 작업 규모가 크거나 하루 이상 지속될 것으로 예상되는 경우 Draft PR을 생성할 수 있다.
- 하나의 PR에는 하나의 기능 또는 하나의 수정 목적만 포함한다.

### 제목 형식

```text
[TYPE] short summary
```

### 예시

```text
[FEAT] add login api
[FIX] correct project validation
[DOCS] update api specification
[REFACTOR] simplify project service
```

### PR 본문에 포함할 내용

- 작업 내용
- 주요 변경 사항
- 테스트 방법
- 관련 Issue
- DB 변경 여부
- API 변경 여부
- Frontend 영향 여부

---

## 9. API 변경 규칙

Backend Repository는 API의 기준 구현을 관리한다.

API Request/Response Schema 또는 endpoint가 변경되는 경우 다음 규칙을 따른다.

- 변경 내용을 PR 본문에 명시한다.
- 관련 API 명세를 함께 수정한다.
- Frontend에 영향을 주는 경우 관련 FE Issue 또는 PR을 생성하거나 연결한다.
- 기존 API와 호환되지 않는 변경은 `Breaking Change`로 명시한다.
- 필드명, 타입, nullable 여부, endpoint 변경 여부를 구체적으로 작성한다.

예시:

```text
Breaking Change: Yes

Changes:
- projectName -> name
- GET /api/projects/{id} response schema updated

Related FE Issue: frontend-repository#21
```

---

## 10. 데이터베이스 변경 규칙

DB Schema 변경이 있는 경우 다음 내용을 PR에 포함한다.

- 변경되는 테이블
- 추가/삭제/변경되는 컬럼
- 제약조건 변경
- Migration 필요 여부
- 기존 데이터 영향 여부

### 원칙

- 운영 DB를 직접 수정하고 코드 변경을 나중에 반영하는 방식은 금지한다.
- Schema 변경은 코드 및 Migration과 함께 관리한다.
- 파괴적인 변경은 기존 데이터 영향을 확인한 후 병합한다.

---

## 11. Frontend 연동 규칙

Frontend와 Backend는 별도의 Repository로 관리한다.

- Frontend에 영향을 주는 API 변경은 관련 FE Issue 또는 PR을 연결한다.
- Frontend 작업이 선행되어야 하는 경우 의존성을 PR 본문에 작성한다.
- API 응답 필드 변경 시 Frontend 담당자가 확인할 수 있도록 변경 내용을 명확히 남긴다.
- 단순 내부 구현 변경으로 API Contract가 변하지 않는 경우 FE 리뷰는 필수가 아니다.

---

## 12. 리뷰 규칙

- `main` 브랜치에는 PR을 통해서만 병합한다.
- 작성자는 자신의 PR을 승인하지 않는다.
- 최소 1명의 다른 Backend 담당자가 승인해야 한다.
- API 변경은 Request/Response Schema를 확인한다.
- DB 변경은 Migration 및 기존 데이터 영향을 확인한다.
- 인증/인가 변경은 권한 검증 흐름을 확인한다.
- 예외 처리와 HTTP Status Code가 API 정책과 일치하는지 확인한다.

### 주요 리뷰 항목

- 요구사항대로 동작하는가
- 도메인 책임이 적절하게 분리되어 있는가
- Service 또는 Controller에 과도한 책임이 집중되지 않았는가
- Transaction 범위가 적절한가
- API Contract가 명확한가
- DB 변경이 안전한가
- 예외 처리가 일관적인가
- 테스트가 필요한 변경에 테스트가 포함되어 있는가

---

## 13. 병합 규칙

- 병합 방식은 `Squash and Merge`로 통일한다.
- 병합 전 작업 브랜치는 최신 `main` 상태를 반영한다.
- 충돌이 발생하면 해당 브랜치 작성자가 해결한다.
- 최소 1명의 리뷰 승인을 받은 후 병합한다.
- 병합 후 원격 작업 브랜치를 삭제한다.
- 필요 없는 로컬 작업 브랜치도 삭제한다.

---

## 14. 배포 반영 규칙

- 이번 프로젝트에서는 별도의 CI/CD 파이프라인을 필수로 두지 않는다.
- `main`에 병합된 코드만 배포 대상으로 사용한다.
- 서버에 반영할 때는 최신 `main`을 기준으로 한다.
- 서버에서 임의로 코드를 수정하지 않는다.
- 긴급 수정도 가능한 한 `fix/*` 브랜치 → PR → `main` 병합 절차를 따른다.

---

## 15. 금지 사항

- `main` 직접 push 금지
- 여러 기능을 하나의 PR에 묶는 것 금지
- 리뷰 없이 `main`에 병합하는 것 금지
- 실패하는 코드 상태로 병합 금지
- API 스키마 변경 후 명세 미수정 금지
- DB Schema를 수동 변경한 뒤 Migration을 남기지 않는 것 금지
- Frontend에 영향을 주는 Breaking Change를 공유하지 않는 것 금지
- 의미 없는 커밋 메시지 사용 금지

금지 예시:

```text
fix
update
final
test
asdf
```

---

## 16. 운영 원칙

- 브랜치는 가능한 한 짧게 유지한다.
- 작업 완료 후 빠르게 PR을 생성한다.
- 큰 기능은 여러 개의 작은 작업 단위로 나눈다.
- 실험성 변경은 별도 브랜치에서 진행하고 정리된 결과만 PR로 올린다.
- FE와 BE 변경이 모두 필요한 기능은 각 Repository에서 별도의 브랜치와 PR을 생성한다.
- 서로 관련된 FE/BE PR은 반드시 링크한다.

---

## 17. 시작 체크리스트

- [ ] `main` Branch Protection 확인
- [ ] 직접 push 제한 확인
- [ ] 브랜치 이름 규칙 확인
- [ ] 커밋 메시지 규칙 확인
- [ ] PR 템플릿 확인
- [ ] 최소 리뷰 승인 1명 설정 확인
- [ ] `Squash and Merge` 설정 확인
- [ ] 병합 후 브랜치 자동 삭제 설정 확인
