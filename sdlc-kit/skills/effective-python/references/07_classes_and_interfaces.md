# 07. Classes and Interfaces — Items 48~57

## Items 요약

### Item 48: 단순한 인터페이스엔 클래스 대신 함수를 받아라
- 파이썬 함수는 일급 객체 → 훅으로 함수 전달 가능
- ✅ `sorted(items, key=len)`
- 상태 필요 시: ✅ `__call__` 클래스 (클로저보다 명확)

### Item 49: `isinstance` 검사 함수보다 객체지향 다형성을 선호하라
- ❌ 거대한 `if isinstance(x, TypeA): ... elif isinstance(x, TypeB): ...`
- ✅ 공통 메서드를 가진 클래스 계층 + 런타임 다형성 디스패치
- 다형성: 읽기·유지·확장·테스트 모두 유리

### Item 50: `super`로 부모 클래스를 초기화하라
- ✅ `super().__init__(...)` — MRO를 따라 협조적 호출
- ❌ `ParentClass.__init__(self, ...)` — 다중 상속 시 문제 발생
- `super()`의 2가지 효과: MRO 존중 + 중복 초기화 방지

### Item 51: 합성 가능한 클래스 확장에는 믹스인을 사용하라
- 믹스인: 작은 기능 단위를 조합하는 부모 클래스
- ✅ 믹스인은 단일 책임을 가지며, 자신의 메서드만 정의
- `__mro__` 확인, `hasattr`/`isinstance`로 충돌 안전성 확보

### Item 52: `@dataclass`로 데이터 중심 클래스를 단순화하라
- 보일러플레이트 제거: `__init__`, `__repr__`, `__eq__` 자동 생성
- `frozen=True`로 불변 객체
- `field(default_factory=list)`로 가변 기본값 안전하게 처리
- `__post_init__`으로 초기화 후 검증 로직 추가

### Item 53: `private`보다 `public` 속성을 선호하라
- `__private` (이름 맹글링) 대신 `_protected` (관례) 사용
- 서브클래스가 접근해야 할 속성은 `_single_leading`
- 진정한 private이 필요하면 `@property`로 getter만 노출

### Item 54: `@classmethod`로 다형성을 구현하라
- ✅ `@classmethod` 팩토리: `cls.from_path(path)`, `cls.from_bytes(data)`
- 인스턴스 생성 로직을 클래스 레벨로 추상화

### Item 55: `__init_subclass__`로 서브클래스 등록을 자동화하라
- 부모 클래스 `__init_subclass__`가 서브클래스 생성 시 자동 호출
- 팩토리 패턴, 플러그인 등록, 설정 검증에 유용

### Item 56: `collections.abc`로 커스텀 컨테이너 타입을 구현하라
- 직접 `__len__`/`__getitem__` 구현보다 ABC 상속 권장
- ABC가 누락 메서드를 알려줌 (예: Sequence면 `__contains__`, `__reversed__` 등)

### Item 57: `typing.NamedTuple`과 `dataclass`의 차이를 알라
| 특성 | NamedTuple | dataclass |
|---|---|---|
| 변경 가능성 | 불변 (tuple처럼) | 가변 (기본값) |
| 상속 | 제한적 | 유연 |
| 언패킹 | 가능 (`a, b = nt`) | 불가 (별도 메서드 필요) |
| 메서드 추가 | 가능 | 가능 |
| `__post_init__` | 없음 | 있음 (검증 로직) |

---

## 코드 작성 시 체크리스트
- [ ] `isinstance` 분기 대신 다형성?
- [ ] `super().__init__()` 사용?
- [ ] 데이터 중심 클래스에 `@dataclass`?
- [ ] 믹스인으로 기능 조합?
- [ ] 훅이 단순하면 함수로 전달?
