# 10. Robustness — Items 80~91

## Items 요약

### Item 80: `try`/`except`/`else`/`finally`의 각 블록을 활용하라
| 블록 | 역할 |
|---|---|
| `try` | 예외가 발생할 수 있는 코드 최소화 |
| `except` | 예외 처리 |
| `else` | try 성공 시 실행 (성공 케이스 분리) |
| `finally` | 예외 여부 무관 정리 코드 |
- `open`은 `try` 밖에 두어야 `OSError`가 `finally`를 건너뜀

### Item 81: 내부 가정은 `assert`로, 누락된 기대는 `raise`로
| 상황 | 도구 |
|---|---|
| 외부 API (호출자 처리) | `raise ValueError("...")` |
| 내부 구현 가정 | `assert x > 0, "x should be positive"` |
- `raise`는 문서화·테스트 대상
- `assert`는 호출자가 잡으면 안 됨
- `python -O`로 assert 비활성화됨 주의

### Item 82: `with` 문으로 자원을 정리하라
- ✅ `with open(path) as f:` — try/finally 수동보다 명확
- 커스텀 컨텍스트 매니저: `__enter__`/`__exit__` 또는 `@contextmanager`

### Item 83: 예외를 구체적으로 만들어라
- ✅ `raise ValueError("...")`, `raise KeyError("...")`
- ❌ `raise Exception("...")` — 너무 광범위
- 필요 시 커스텀 예외 클래스 (Exception 상속)

### Item 84: `finally` 블록에서 예외가 삼켜지지 않게 하라
- `finally` 내부에서 발생한 예외는 원래 예외를 덮어씀
- ✅ `finally`는 정리 전용 (로깅 정도만)

### Item 85: `else` 블록에서 예외를 최소화하라
- `else` 블록은 try 성공 시만 실행 → 예외 발생 시 except에 잡히지 않음
- ✅ `else`에는 간단한 성공 처리만 배치

### Item 86: `raise from`으로 예외 연쇄를 명확히 하라
- ✅ `raise DatabaseError("connection failed") from original_error`
- `__cause__`에 원인 예외가 기록되어 디버깅에 유용

### Item 87: 제너레이터에서 자원 정리를 위해 `try`/`finally`를 사용하라
- 제너레이터가 일찍 종료되어도 자원 정리 보장
- ✅ `try: yield from ... finally: cleanup()`

### Item 88: `contextlib`의 `suppress`와 `redirect_stderr`를 알라
- `contextlib.suppress(FileNotFoundError)`: 특정 예외 침묵
- `contextlib.redirect_stderr(target_stream)`: stderr 리다이렉트
- `contextlib.redirect_stdout()`도 있음

### Item 89: `atexit`으로 프로세스 종료 시 정리를 등록하라
- ✅ `import atexit; atexit.register(cleanup)`
- 정상 종료 시에만 실행 (SIGKILL 등에는 미동작)

### Item 90: `signal`로 프로세스 신호를 처리하라
- ✅ `signal.signal(signal.SIGINT, handler)` — Ctrl+C 처리
- asyncio에서는 `loop.add_signal_handler()` 사용

### Item 91: 모듈 수준 코드는 `if __name__ == "__main__":` 아래에 배치하라
- 임포트 시 실행되지 않도록 보호
- ✅ 테스트/데모/진입점만 `if __name__ == "__main__":` 아래에

---

## 코드 작성 시 체크리스트
- [ ] `try/except/else/finally` 각 블록 올바르게 사용?
- [ ] 외부 API는 `raise`, 내부 가정은 `assert`?
- [ ] 자원 정리에 `with` 문 사용?
- [ ] `raise Exception` 대신 구체적 예외?
- [ ] `raise from`으로 예외 연쇄?
- [ ] 모듈 코드 `if __name__ == "__main__":` 보호?
