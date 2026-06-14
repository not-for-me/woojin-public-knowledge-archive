# 13. Testing and Debugging — Items 108~115

## Items 요약

### Item 108: `TestCase` 서브클래스에서 관련 동작을 검증하라
- ✅ `class MyTest(TestCase): def test_method(self):`
- 헬퍼: `assertEqual`, `assertTrue`, `assertRaises` (assert보다 상세한 출력)
- `subTest()`로 데이터 기반 테스트 보일러플레이트 감소

### Item 109: 단위 테스트보다 통합 테스트를 선호하라
- 파이썬은 동적 언어 → 컴포넌트 상호작용 검증이 가장 중요
- ✅ 통합 테스트 기본, 엣지 케이스만 단위 테스트 추가
- Mock은 꼭 필요할 때만 (과도한 Mock은 테스트 신뢰도 저하)

### Item 110: `setUp`/`tearDown`/`setUpModule`/`tearDownModule`로 테스트를 격리하라
- `setUp` / `tearDown`: 각 테스트 메서드 전후
- `setUpClass` / `tearDownClass`: 클래스당 1회 (비용이 큰 작업)
- `setUpModule` / `tearDownModule`: 모듈당 1회

### Item 111: `Mock`으로 복잡한 의존성을 시뮬레이션하라
- ✅ `from unittest.mock import Mock, patch`
- `mock.return_value` / `mock.side_effect`로 동작 제어
- `patch("module.ClassName")`으로 특정 범위에서만 대체
- ⚠️ Mock은 인터페이스 불일치를 감춤 → 필요한 최소한만

### Item 112: `pdb`로 대화형 디버깅을 수행하라
- ✅ `import pdb; pdb.set_trace()` 또는 `breakpoint()` (3.7+)
- 명령어: `h`(help), `n`(next), `s`(step into), `c`(continue), `l`(list), `p`(print)
- `pdb.post_mortem()`: 예외 발생 직후 디버깅 진입

### Item 113: `tracemalloc`으로 메모리 사용을 추적하라
- ✅ `tracemalloc.start()` → `snapshot = tracemalloc.take_snapshot()`
- `snapshot.statistics("lineno")`로 라인별 메모리 할당 확인
- 두 스냅샷 비교로 메모리 누수 탐지

### Item 114: `gc` 모듈로 순환 참조를 디버깅하라
- `gc.get_objects()`로 모든 객체 조회
- `gc.get_referrers(obj)` / `gc.get_referents(obj)`로 참조 그래프 추적
- `gc.collect()`로 순환 참조 강제 수집

### Item 115: `__debug__`와 `assert`를 조건부 코드 실행에 활용하라
- `assert`는 `python -O`에서 제거되므로(Item 81), 조건부 실행에는 `if __debug__:` 사용
- `__debug__`는 인터프리터 실행 시 결정되어 변경 불가

---

## 코드 작성 시 체크리스트
- [ ] 통합 테스트를 기본으로?
- [ ] `setUp`/`tearDown`으로 테스트 격리?
- [ ] Mock은 최소한으로?
- [ ] `breakpoint()`로 디버깅?
- [ ] 메모리 문제에 `tracemalloc` 활용?
