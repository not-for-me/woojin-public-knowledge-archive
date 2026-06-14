# 03. Loops and Iterators — Items 17~24

## Items 요약

### Item 17: `range`보다 `enumerate`를 선호하라
- ✅ `for rank, flavor in enumerate(flavors, 1):`
- ❌ `for i in range(len(flavors)): flavor = flavors[i]`
- 두 번째 인자로 시작 카운트 지정 가능

### Item 18: 병렬 처리에는 `zip`을 사용하라
- ✅ `for name, count in zip(names, counts, strict=True):`
- 길이가 다를 때 기본은 가장 짧은 쪽에 맞춤
- `strict=True` (3.10+)로 길이 불일치 시 예외 발생
- `itertools.zip_longest`로 기본값 채우기

### Item 19: `for`/`while` 루프 뒤의 `else` 블록을 피하라
- 루프 `else`는 `break` 없이 완료 시 실행 (직관과 반대)
- ❌ `for x in seq: if cond: break else: not_found()`
- ✅ 헬퍼 함수 + 조기 `return` 또는 플래그 변수 사용

### Item 20: 함수 내에서 `return` 타입을 일관되게 유지하라
- `return (value)` vs `return` 혼용 금지 → 항상 같은 형태 반환
- `@dataclass` 결과 객체 또는 예외로 통일

### Item 21: `send`로 제너레이터에 데이터를 전달하지 마라
- `generator.send(value)`는 양방향 통신을 가능케 하지만 복잡도 증가
- ✅ 대부분의 경우 `send` 대신 이터러블을 인자로 전달

### Item 22: `throw`로 제너레이터에 상태 변경을 전달하지 마라
- `generator.throw(Exception)`은 예외를 제너레이터 안으로 전달
- ✅ 대부분의 경우 throw보다 일반적인 예외 전파 패턴 사용

### Item 23: 이터레이터가 1회만 소비됨을 알라
- 이터레이터는 한 번 소비하면 재사용 불가
- ✅ 리스트로 구체화하거나 `itertools.tee`로 복제
- ❌ 소비된 이터레이터를 다시 순회하는 버그 주의

### Item 24: `itertools`를 알라
| 함수 | 용도 |
|---|---|
| `chain` | 여러 이터러블 연결 |
| `cycle` | 무한 순환 |
| `repeat` | 값 반복 |
| `combinations`/`permutations` | 조합/순열 생성 |
| `product` | 데카르트 곱 |
| `takewhile`/`dropwhile` | 조건 기반 자르기 |
| `groupby` | 연속된 키로 그룹핑 |

---

## 코드 작성 시 체크리스트
- [ ] `range(len(...))` 대신 `enumerate` 사용?
- [ ] 병렬 반복에 `zip`(또는 `strict=True`) 사용?
- [ ] 루프 `else` 블록 없음?
- [ ] 이터레이터 재사용 문제 없음?
