# 09. Concurrency and Parallelism — Items 67~79

## Items 요약

### Item 67: 자식 프로세스 관리엔 `subprocess`를 사용하라
- ✅ `subprocess.run()` — 단순 실행
- ✅ `Popen` + `communicate(timeout=...)` — 고급 제어
- `poll()`로 상태 확인, `communicate()`로 종료 대기

### Item 68: 블로킹 I/O엔 스레드를, 병렬성엔 쓰지 마라
- GIL 때문에 CPU 병렬 무용, I/O 병렬에는 효과적
- 시스템 콜 직전 GIL 해제 → I/O 병렬화
- ✅ 블로킹 I/O: `Thread(target=slow_io)`
- ❌ CPU 집약 작업: `ProcessPoolExecutor` 사용

### Item 69: 스레드 데이터 경쟁을 막으려면 Lock을 사용하라
- GIL도 데이터 구조 보호 ❌ → `threading.Lock` 필요
- ✅ `with lock:` 컨텍스트 매니저로 획득/해제
- `counter += 1`도 원자적이지 않음 (읽기→계산→쓰기)

### Item 70: 스레드 간 작업 조정엔 `Queue`를 사용하라
- ✅ `queue.Queue` — 스레드 안전한 FIFO 큐
- `get()` / `put()`으로 작업 항목 전달
- 작업 완료 추적: `task_done()` / `join()`

### Item 71: `ThreadPoolExecutor`로 I/O 병렬 처리를 단순화하라
- ✅ `from concurrent.futures import ThreadPoolExecutor`
- `map()` / `submit()` + `as_completed()` 패턴
- 수동 스레드 관리보다 간단하고 안전

### Item 72: 협력적 병렬 처리를 위해 코루틴을 고려하라
- `async def` + `await`: 단일 스레드에서 협력적 멀티태스킹
- 스레드보다 가볍고, GIL 문제 없음
- asyncio는 I/O 바운드 작업에 적합

### Item 73: `async for`, `async with`를 올바르게 이해하라
- `async for`: 비동기 이터레이터 소비
- `async with`: 비동기 컨텍스트 매니저
- 일반 `for`/`with`와 혼용 금지

### Item 74: `asyncio` 이벤트 루프를 직접 조작하지 마라
- ✅ `asyncio.run(main())` — 진입점
- ✅ `asyncio.create_task(coro())` — 태스크 생성
- ❌ `loop.run_until_complete()` 직접 호출

### Item 75: `asyncio.Task`로 동시 작업을 예약하라
- `asyncio.create_task()`로 코루틴을 태스크로 예약
- `asyncio.gather(*tasks)`로 여러 태스크 대기
- `asyncio.wait(tasks, return_when=FIRST_COMPLETED)`로 조건부 대기

### Item 76: `asyncio` 타임아웃과 취소를 다뤄라
- ✅ `asyncio.wait_for(coro(), timeout=10.0)` — 타임아웃
- ✅ `asyncio.as_completed(tasks, timeout=...)` — 시간 제한 완료
- `Task.cancel()` — 취소 요청 (CancelledError 핸들링 필수)

### Item 77: CPU 병렬성엔 `ProcessPoolExecutor`를 사용하라
- 멀티프로세스: GIL 우회, 각 프로세스가 별도 코어
- ✅ `from concurrent.futures import ProcessPoolExecutor`
- ✅ 데이터 병렬: `map()`으로 입력 분배
- ⚠️ 프로세스 간 데이터 전달 비용 (직렬화 오버헤드)

### Item 78: `concurrent.futures`로 I/O와 CPU 작업을 혼합하라
- I/O: `ThreadPoolExecutor` / CPU: `ProcessPoolExecutor`
- `wait()` / `as_completed()`로 통합 대기
- asyncio의 `run_in_executor()`로 동기 함수 실행

### Item 79: 공유 상태를 피하라 (디자인 원칙)
- 스레드: Lock으로 상태 보호 (복잡도 증가)
- 프로세스: 공유 상태 없음 (메시지 전달)
- 코루틴: 단일 스레드, 자연적 직렬화
- **최선의 설계**: 공유 상태 최소화, 메시지 전달 지향

---

## 코드 작성 시 체크리스트
- [ ] 블로킹 I/O에 스레드 / CPU에 프로세스 풀?
- [ ] Lock 사용으로 데이터 경쟁 방지?
- [ ] asyncio 사용 시 `async for`/`async with` 올바르게?
- [ ] `asyncio.run()`으로 진입 / 루프 직접 조작 금지?
- [ ] 타임아웃 처리?
