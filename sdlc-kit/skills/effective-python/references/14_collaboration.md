# 14. Collaboration — Items 116~124

## Items 요약

### Item 116: 커뮤니티 빌드 모듈을 찾는 곳을 알라
- ✅ PyPI (Python Package Index): https://pypi.org
- 설치: `python3 -m pip install package_name`
- venv와 함께 사용해 프로젝트별 의존성 격리

### Item 117: 격리되고 재현 가능한 의존성엔 가상 환경을 사용하라
- ✅ `python3 -m venv myproject`
- `source bin/activate` / `deactivate`
- `pip freeze > requirements.txt` — 의존성 저장
- `pip install -r requirements.txt` — 재현
- ⚠️ 전역 설치는 의존성 지옥 유발

### Item 118: 모든 함수·클래스·모듈에 도큐스트링을 작성하라
- 모듈: 첫 줄에 목적, 이후 주요 클래스/함수 소개
- 클래스: 동작·주요 속성·서브클래스 지침
- 함수: 인자·반환값·발생 예외
- 타입 어노테이션이 있으면 도큐스트링에서 타입 정보 생략 (중복 방지)

### Item 119: 모듈과 패키지를 조직화하라
- `__init__.py`로 패키지의 공개 API 정의
- ✅ `from mypackage import PublicAPI` — 내부 모듈 노출 최소화
- `__all__`로 `from module import *`의 범위 제한

### Item 120: 순환 의존성을 해결하라
- A → B → A 순환: `import`를 함수 내부로 이동 (지연 임포트)
- 또는 공통 의존성을 별도 모듈로 분리
- ✅ 설계 단계에서 순환 의존성을 미리 방지

### Item 121: `warnings`로 마이그레이션을 안내하라
- ✅ `import warnings; warnings.warn("use new_func() instead", DeprecationWarning)`
- `-W error`로 경고를 예외로 전환 (CI에서 유용)
- `filterwarnings`로 특정 경고만 제어

### Item 122: `typing`으로 정적 타입 검사를 활용하라
- ✅ 함수 인자/반환에 타입 어노테이션
- `Optional[X]` = `X | None`, `Union[X, Y]` = `X | Y`
- `TypeVar` + `Generic`으로 제네릭 타입
- 컬렉션: `list[int]`, `dict[str, float]`
- `Protocol`로 구조적 서브타이핑 (덕 타이핑 명시화)

### Item 123: `typing.Protocol`로 정적 덕 타이핑을 정의하라
- ✅ `class Drawable(Protocol): def draw(self) -> None: ...`
- 명시적 상속 없이도 구조가 맞으면 타입 검사 통과
- `@runtime_checkable`로 `isinstance`에도 사용 가능

### Item 124: `@overload`로 복잡한 시그니처를 문서화하라
- ✅ 같은 함수의 여러 타입 시그니처 선언
- 실제 구현은 `Any` 타입으로
- 타입 검사기와 IDE에게 정확한 타입 정보 제공

---

## 코드 작성 시 체크리스트
- [ ] 가상 환경(venv) 사용?
- [ ] 도큐스트링 작성?
- [ ] 타입 어노테이션 사용?
- [ ] 패키지 `__init__.py`에서 공개 API 정의?
- [ ] 순환 의존성 없음?
- [ ] 마이그레이션 시 `warnings` 활용?
