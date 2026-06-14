# 12. Data Structures and Algorithms — Items 100~107

## Items 요약

### Item 100: `key` 파라미터로 복잡한 기준에 따라 정렬하라
- ✅ `items.sort(key=lambda x: (-x.weight, x.name))` — weight 내림, name 오름
- 튜플 반환으로 여러 기준 우선순위 결합
- 단항 음수로 개별 기준 방향 뒤집기 가능 (숫자만)

### Item 101: `sort`와 `sorted`의 차이를 알라
| 특성 | `list.sort()` | `sorted()` |
|---|---|---|
| 동작 | 제자리 정렬 (원본 수정) | 새 리스트 반환 |
| 입력 타입 | list만 | 모든 이터러블 |
| 메모리 | 효율적 (복사 없음) | 복사본 생성 |
- 원본 보존 필요 → `sorted()`, 성능 중요 → `sort()`

### Item 102: 정렬된 시퀀스 검색엔 `bisect`를 고려하라
- ✅ `index = bisect_left(data, value)` — 로그 시간 이진 검색
- `list.index()`는 선형 시간 → 대규모 데이터에서 차이 큼
- 100만 개에서 `bisect_left` = 선형 20개 검색과 비슷

### Item 103: 우선순위 큐엔 `heapq`를 사용하라
- ✅ `heapq.heappush(queue, item)`, `heapq.heappop(queue)` — O(log n)
- 최소 힙이 기본: `heappop`은 항상 최소값 반환
- 최대 힙: 음수 키 또는 `(-priority, item)` 튜플

### Item 104: `collections.deque`로 효율적인 양방향 큐를 구현하라
- ✅ `deque(maxlen=N)` — 고정 크기 큐, 초과 시 자동 pop
- `append`/`appendleft` + `pop`/`popleft` — 모두 O(1)
- 리스트의 `pop(0)`은 O(n)이므로 대규모 큐에는 deque 필수

### Item 105: `datetime`으로 시간을 다루고 `time`은 피하라
- ✅ `from datetime import datetime, timezone, timedelta`
- 타임존: `datetime.now(tz=timezone.utc)` — 항상 tz-aware
- 연산: `datetime + timedelta(hours=1)`
- 포매팅: `dt.strftime("%Y-%m-%d")` / `datetime.fromisoformat(s)`
- `time.sleep()`은 차단용으로만 (시간 연산 ❌)

### Item 106: `decimal`로 정밀한 10진 연산을 수행하라
- 부동소수점: `0.1 + 0.2 != 0.3` — 금융 계산에 부적합
- ✅ `Decimal("0.10") + Decimal("0.20") == Decimal("0.30")`
- `Decimal.from_float(0.1)`로 float → 정확한 Decimal 변환
- 정밀도와 반올림 모드 설정: `getcontext().prec = 28`

### Item 107: `copyreg`로 커스텀 직렬화를 구성하라
- `pickle`이 기본 처리 못하는 객체 직렬화
- ✅ `copyreg.pickle(MyType, pickle_fn, unpickle_fn)`로 등록

---

## 코드 작성 시 체크리스트
- [ ] 정렬 기준에 `key` 함수 사용?
- [ ] 이진 검색에 `bisect` 사용?
- [ ] 우선순위 큐에 `heapq`?
- [ ] 양방향 큐에 `deque`?
- [ ] 날짜/시간에 `datetime` (tz-aware)?
- [ ] 금융 계산에 `decimal`?
