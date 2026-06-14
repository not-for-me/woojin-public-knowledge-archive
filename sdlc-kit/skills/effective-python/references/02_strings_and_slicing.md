# 02. Strings and Slicing — Items 10~16

## Items 요약

### Item 10: `bytes`와 `str`의 차이를 알라
- `bytes` = raw 8비트, `str` = 유니코드 코드 포인트. 서로 호환되지 않음
- **유니코드 샌드위치**: 입출력 경계에서만 encode/decode, 코어는 str 사용
- `bytes + str`, `bytes == str` (같은 ASCII도) ❌
- 파일 입출력 시 `encoding=` 명시 (시스템 기본에 의존 금지)

### Item 11: C 스타일 / `str.format`보다 f-string을 선호하라
- ✅ `f"Hello, {name}! Value: {value:.2f}"`
- ❌ `"Hello, %s!" % name`
- ❌ `"Value: {:.2f}".format(value)`
- f-string은 표현식, 포맷 스펙, 타입 변환까지 지원

### Item 12: `str` 슬라이싱에서 시작/끝 인덱스를 생략하라
- `seq[:5]` (처음 5개), `seq[-3:]` (마지막 3개), `seq[:]` (전체 복사)
- 시작/끝을 명시적으로 쓰면 잡음만 추가되고 버그 유발

### Item 13: 슬라이싱보다 `start`, `end`, `stride`를 조심히 다뤄라
- `stride` (세 번째 인자)는 가독성을 해침
- `seq[::2]` (짝수 인덱스), `seq[::-1]` (역순) 정도만 허용
- 복잡한 스트라이드는 `islice`나 명시적 루프로 대체

### Item 14: 슬라이싱으로 단일 요소를 할당하지 마라
- 슬라이스 할당(`seq[2:4] = [...]`)은 새 리스트 생성 없이 제자리 교체
- 단일 요소는 인덱스로 할당 (❌ `seq[:1] = [x]`)

### Item 15: star expression으로 여러 요소를 언패킹하라
- `first, *middle, last = items`
- 별표 표현식은 항상 list를 생성 (이터레이터도 리스트로 구체화 주의)

### Item 16: `get` / `KeyError` / `in`보다 `dict`의 `setdefault`를 고려하라
- 카운터/누락 키 처리: ✅ `counts.get(key, 0)`
- 리스트 값: ✅ `(names := votes.get(key)) is None` 패턴
- 딕셔너리 생성 직접 통제 시: ✅ `defaultdict`

---

## 코드 작성 시 체크리스트
- [ ] f-string 사용? (❌ C 스타일 %, str.format)
- [ ] 파일 입출력에 `encoding=` 명시?
- [ ] 유니코드 샌드위치 패턴 준수?
- [ ] 슬라이스 생략으로 간결하게?
