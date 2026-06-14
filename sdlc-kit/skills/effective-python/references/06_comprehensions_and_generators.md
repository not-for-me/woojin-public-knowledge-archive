# 06. Comprehensions and Generators — Items 40~47

## Items 요약

### Item 40: `map`/`filter` 대신 컴프리헨션을 사용하라
- ✅ `[x**2 for x in a if x % 2 == 0]`
- ❌ `list(map(lambda x: x**2, filter(lambda x: x % 2 == 0, a)))`
- 딕셔너리/셋 컴프리헨션도 동일: `{x: x**2 for x in a}`
- ⚠️ 컴프리헨션은 전체 결과를 메모리에 구체화 (대용량 주의)

### Item 41: 컴프리헨션에서 제어 부분식을 2개 이하로 제한하라
- ✅ 2단계 평탄화: `[x for row in matrix for x in row]`
- ✅ 2차원 변환: `[[x**2 for x in row] for row in matrix]`
- ❌ 3개 이상: 일반 `for` 루프 + 헬퍼 함수로 분리

### Item 42: 할당 표현식(`:=`)으로 컴프리헨션의 반복을 줄여라
- 조건과 값에서 같은 계산 반복 방지
- ✅ `[result for x in data if (result := process(x)) is not None]`
- ⚠️ walrus 변수는 바깥 스코프로 누출됨

### Item 43: 리스트 컴프리헨션 대신 제너레이터 표현식을 고려하라
- ✅ `(x**2 for x in range(1_000_000))` — lazy evaluation
- 메모리 효율: 제너레이터는 한 번에 한 항목만 생성
- 필요 시 리스트로 변환: `list(gen_expr)`

### Item 44: `yield from`으로 여러 제너레이터를 합성하라
- ✅ `yield from gen1; yield from gen2`
- 수동 `for item in gen: yield item`보다 간결하고 성능 좋음
- 중첩 제너레이터 합성에 유용

### Item 45: `send` 메서드는 제너레이터와 코루틴을 혼동하게 한다
- `generator.send(value)`는 제너레이터를 코루틴처럼 사용 가능
- ❌ 대부분 일반 인자 전달로 충분
- 진정한 코루틴이 필요하면 `async def` + `asyncio` 사용

### Item 46: `throw`로 제너레이터 예외를 전달하지 마라
- `generator.throw(Exception)` — 제너레이터 제어 흐름을 복잡하게 함
- ❌ 대부분 예상치 못한 동작 유발

### Item 47: `itertools`를 충분히 활용하라
| 함수 | 용도 |
|---|---|
| `islice` | 이터레이터 슬라이싱 (lazy) |
| `chain` | 연결 |
| `takewhile` | 조건까지 소비 |
| `dropwhile` | 조건 이후부터 소비 |
| `filterfalse` | 조건 거짓인 항목 |
| `accumulate` | 누적 합계/연산 |
| `starmap` | 튜플 언패킹 후 map |

---

## 코드 작성 시 체크리스트
- [ ] 컴프리헨션 제어식 2개 이하?
- [ ] 대용량 데이터에 제너레이터 표현식 사용?
- [ ] `yield from`으로 제너레이터 합성?
- [ ] `send`/`throw` 사용 지양?
