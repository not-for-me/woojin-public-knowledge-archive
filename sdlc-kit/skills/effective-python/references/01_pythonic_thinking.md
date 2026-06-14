# 01. Pythonic Thinking — Items 1~9

## Items 요약

### Item 1: 사용 중인 Python 버전을 파악하라
- `python --version` / `sys.version_info` / `sys.implementation.name`
- Python 2는 2020년 종료. PyPy 등 대체 런타임은 별도 명령어 사용

### Item 2: PEP 8 스타일 가이드를 따르라
- 들여쓰기 4칸, 한 줄 79자 이하
- 네이밍: 함수/변수 `snake_case`, 클래스 `PascalCase`, 상수 `ALL_CAPS`, 비공개 `__double_leading`
- 빈 컨테이너 검사: `if not x` (❌ `len(x) == 0`)
- 자동화 도구: `black`, `pylint`, `ruff`

### Item 3: 컴파일 타임 에러 검출을 기대하지 마라
- 파이썬은 동적 언어 → 대부분의 에러는 런타임에 발견
- SyntaxError만 로드 시 검출
- 타입 힌트 + mytype/pyright로 정적 검증 보강

### Item 4: 변수 스코프 규칙을 이해하라
- `LEGB` 규칙: Local → Enclosing → Global → Built-in
- 할당 시 변수는 현재 스코프에 생성. 전역 수정은 `global`, 감싼 스코프는 `nonlocal`

### Item 5: 복잡한 표현식보다 헬퍼 함수를 사용하라
- 복잡한 조건/표현식을 1줄로 억지로 쓰지 말고 헬퍼 함수로 분리
- 명확성 > 간결함

### Item 6: 인덱스를 사용하지 말고 언패킹하라
- 튜플/시퀀스는 인덱스 대신 `x, y = point` 형태로 직접 언패킹
- `*` 캐치올 언패킹: `first, *middle, last = items`

### Item 7: `range`보다 `enumerate`를 선호하라
- ✅ `for i, item in enumerate(items, start=0):`
- ❌ `for i in range(len(items)): item = items[i]`

### Item 8: 여러 값을 반환하려면 언패킹을 사용하라
- 함수는 여러 값을 `return a, b` 형태로 반환
- 호출부에서 `a, b = func()`로 한 번에 언패킹
- 4개 이상은 전용 결과 객체(dataclass) 사용 (Item 31)

### Item 9: 조건식에서 `:=` (walrus 연산자)를 적절히 활용하라
- 할당과 조건 검사를 동시에: `if (n := len(a)) > 10:`
- 중복 제거에 유용하지만 과용 금지
- 컴프리헨션 내 할당 표현식 주의: 바깥 스코프로 누출됨 (Item 42)

---

## 코드 작성 시 체크리스트
- [ ] 빈 컨테이너 검사에 `if not x` 사용?
- [ ] 시퀀스 인덱싱 대신 언패킹 사용?
- [ ] 조건식 중복에 walrus 연산자 고려?
