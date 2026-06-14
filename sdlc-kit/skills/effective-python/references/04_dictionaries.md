# 04. Dictionaries — Items 25~29

## Items 요약

### Item 25: 딕셔너리 삽입 순서에 의존할 때 주의하라
- Python 3.7+ dict는 삽입 순서 보존 (언어 명세)
- 덕 타이핑: dict처럼 보이는 커스텀 타입은 순서 미보장 가능
- 대응책:
  - 순서에 의존하지 않는 코드 작성
  - `isinstance(x, dict)` 런타임 검사
  - 타입 어노테이션 + 정적 분석
- 빈번한 `popitem` → `collections.OrderedDict` 고려

### Item 26: 누락 키 처리엔 `in`/`KeyError`보다 `get`을 선호하라
| 방법 | 적합 상황 |
|---|---|
| `dict.get(key, default)` | 단순 값(카운터 등), 가장 간결 |
| `votes.setdefault(key, [])` | 리스트 값 (단, 기본값 항상 생성) |
| `if key not in dict:` | 키 존재 여부만 확인할 때 |
| `try: val = d[key] except KeyError:` | 예외 처리가 자연스러운 흐름일 때 |

- 카운터: ✅ `counts.get(key, 0)` — 한 번의 접근+할당
- 리스트 값: ✅ `(names := votes.get(key)) is None:` 패턴

### Item 27: 내부 상태에는 `setdefault`보다 `defaultdict`를 선호하라
- `setdefault`는 키 존재 여부와 무관히 매번 기본값 객체 생성 (비용 문제)
- ✅ `defaultdict(list)` — 누락 키 접근 시에만 자동 생성
- ⚠️ `defaultdict`는 키 접근 시에만 생성: `d.get(key)`는 생성 안 함
- `defaultdict`는 딕셔너리 생성을 직접 통제할 때만 사용

### Item 28: 커스텀 컨테이너 타입에는 `__missing__`을 사용하라
- `defaultdict`로 안 될 때 `dict` 서브클래스에 `__missing__` 구현
- `__missing__(key)`는 `d[key]`에서 키가 없을 때만 호출됨
- `d.get(key)`에서는 호출 안 됨

### Item 29: 복잡한 내부 상태에는 중첩 딕셔너리 대신 클래스를 사용하라
- 깊은 중첩 `dict[dict[dict[...]]]` → 클래스 계층으로 리팩터링
- `dataclass` + `field(default_factory=...)` 조합 권장
- `TypedDict`로 dict 구조에 타입 부여 가능

---

## 코드 작성 시 체크리스트
- [ ] 카운터/누락 값에 `get(key, default)` 사용?
- [ ] `defaultdict` 고려?
- [ ] 3단계 이상 중첩 dict 대신 클래스 계층?
- [ ] 딕셔너리 순서 의존 코드가 덕타이핑 안전한가?
