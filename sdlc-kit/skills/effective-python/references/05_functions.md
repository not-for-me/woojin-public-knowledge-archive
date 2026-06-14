# 05. Functions — Items 30~39

## Items 요약

### Item 30: 함수 인자가 변경될 수 있음을 알라
- 파이썬 인자는 참조 전달 (가변 객체 수정 가능)
- 보호: 슬라이스 `[:]` / `dict.copy()` / `copy.deepcopy`
- 함수가 인자를 수정한다면 명시적으로 문서화

### Item 31: 3개 초과 변수 언패킹 대신 전용 결과 객체를 반환하라
- 튜플 반환 + 언패킹은 3개 이하로 제한
- ✅ `@dataclass` 경량 클래스를 반환

### Item 32: `None` 반환보다 예외 발생을 선호하라
- `None`은 0/빈 문자열과 구분 불가 → 미묘한 버그
- ✅ 문서화된 예외(`ValueError`, `TypeError`) 발생
- ❌ `return None` (특별한 의미로 사용 금지)

### Item 33: 가변 인자(`*args`)를 적절히 사용하라
- ✅ `def log(message, *values):` — 위치 인자 가변 수신
- ⚠️ `*args` 앞에 새 위치 인자 추가 시 기존 호출부 깨짐
- 💡 새 위치 인자는 키워드 전용 인자로 추가

### Item 34: 키워드 인자로 명확성을 확보하라
- ✅ `timeout=5`, `retry=True` — 인자 의미를 호출부에서 명확히
- 위치+키워드 혼용으로 유연성 유지
- 기본값은 한 번만 평가됨 (가변 기본값 ❌)

### Item 35: 위치 전용 인자와 키워드 전용 인자로 명확성을 높여라
- `/` 앞: 위치 전용 (호출자가 키워드 지정 불가)
- `*` 뒤: 키워드 전용 (호출자가 반드시 키워드로 지정)
- ✅ `def safe_division(value, divisor, *, ignore_overflow=False):`

### Item 36: 중첩 함수 대신 클로저를 고려하라
- 클로저로 상태를 캡처할 수 있지만, `nonlocal` 필요 시 복잡도 증가
- ✅ 상태가 복잡하면 `__call__` 클래스가 더 명확 (Item 48)

### Item 37: 내장 타입을 확장할 때는 `collections.abc`를 사용하라
- ✅ `from collections.abc import Sequence, MutableMapping`
- 커스텀 시퀀스/매핑은 ABC 상속 → 필요한 메서드 누락 방지

### Item 38: `functools.wraps`로 데코레이터 메타데이터를 유지하라
- 데코레이터는 기본적으로 `__name__`/`__doc__`을 가림
- ✅ `@functools.wraps(func)`로 원본 함수 메타데이터 보존

### Item 39: `functools.partial`로 인자를 미리 채워라
- ✅ `add_five = partial(add, 5)` — 콜백/인터페이스 연결에 유용
- 키워드 인자도 미리 채울 수 있음

---

## 코드 작성 시 체크리스트
- [ ] `None` 반환 대신 예외 발생?
- [ ] 4개 이상 반환값에 `@dataclass` 사용?
- [ ] 가변 `*args` 뒤에 새 인자 추가 금지?
- [ ] 키워드 전용 인자(`*`) 활용?
- [ ] `@functools.wraps`로 데코레이터?
