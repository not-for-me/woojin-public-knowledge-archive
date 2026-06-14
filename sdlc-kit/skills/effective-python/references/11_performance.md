# 11. Performance — Items 92~99

## Items 요약

### Item 92: 최적화 전에 프로파일링하라
- 직관은 틀리기 쉬움 → `cProfile`로 측정
- ✅ `Profile().runcall(test)` → `Stats(profiler).sort_stats("cumtime").print_stats()`
- `print_callers()` / `print_callees()`로 호출 관계 파악

### Item 93: `timeit` 마이크로벤치마크로 성능 핵심 코드를 최적화하라
- ✅ `timeit.timeit(stmt="probe in numbers", setup="numbers = set(...)", globals=globals(), number=N)`
- CLI: `python -m timeit -s "setup" "stmt"`
- 비교 측정: `list` vs `set` 멤버십 → set이 1000배 빠름

### Item 94: 파이썬을 다른 언어로 교체할 시점과 방법을 알라
- 전면 재작성 전에 프로파일링·알고리즘 개선·네이티브 통합 먼저 시도
- 순서: 프로파일링 → 알고리즘 개선 → C 확장 → 다른 언어

### Item 95: `ctypes`로 네이티브 모듈을 호출하라
- ✅ C 동적 라이브러리(.dylib/.so) 직접 호출
- C 타입 매핑: `ctypes.c_int`, `ctypes.c_double` 등
- CPython에서만 동작 (PyPy 등에서 ❌)

### Item 96: C 확장 모듈 작성 시 `pybind11`을 고려하라
- C++에서 파이썬 확장 모듈을 만드는 현대적 방법
- C API 직접 사용보다 안전하고 표현력 좋음

### Item 97: 지연 임포트로 시작 시간을 최적화하라
- 모듈 레벨 임포트 대신 함수/메서드 내부에서 임포트
- ✅ `def func(): import heavy_lib; heavy_lib.do()`
- CLI 도구나 서비스 시작 시간에 특히 유용

### Item 98: C 확장에서 메모리 관리를 위해 `Py_buffer`를 사용하라
- 버퍼 프로토콜을 통한 zero-copy 데이터 공유
- `memoryview` + `cast()`로 타입 캐스팅 없이 메모리 접근

### Item 99: `__slots__`로 인스턴스 메모리를 절약하라
- ✅ `class MyClass: __slots__ = ("x", "y")`
- `__dict__`를 없애 인스턴스당 메모리 약 60% 절약
- ⚠️ `__slots__` 상속에 제약 있음, 다중 상속 시 주의
- 디버깅·동적 속성이 필요한 클래스에는 부적합

---

## 코드 작성 시 체크리스트
- [ ] 최적화 전 프로파일링?
- [ ] 지연 임포트로 시작 시간 최적화?
- [ ] 대량 인스턴스에 `__slots__` 고려?
- [ ] `timeit`으로 구현 비교?
