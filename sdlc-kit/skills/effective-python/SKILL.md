---
name: sdlc-kit-effective-python
description: "ID: effective-python — Item-by-item Python code quality guide from Effective Python 3rd Edition (124 items). Activate when writing or reviewing Python code."
tools: [Read, Write, Bash]
---

# Effective Python 3rd Edition — 124 Items Guide

When writing or reviewing Python code, follow the rules below. Each category links to a deeper reference file for the full item-by-item breakdown.

---

## 🏛️ A. Pythonic Foundation (Items 1~16)

| Key Rules | Reference |
|-----------|-----------|
| ✅ `if not x` for empty containers (❌ `len(x) == 0`) | `references/01_pythonic_thinking.md` |
| ✅ f-strings over `%` / `.format()` | `references/02_strings_and_slicing.md` |
| ✅ Unpacking over indexing: `x, y = point` | |
| ✅ `:=` walrus for repeated expressions in conditions | |
| ✅ Unicode sandwich: encode/decode at I/O boundaries only | |
| ✅ Slicing: omit start/end when possible (`seq[:5]`) | |
| ❌ Complex stride (`seq[::2]` only, no `seq[2:10:3]`) | |

---

## 🗂️ B. Collections & Data Structures (Items 17~29, 100~107)

| Key Rules | Reference |
|-----------|-----------|
| ✅ `enumerate` over `range(len(...))` | `references/03_loops_and_iterators.md` |
| ✅ `zip(..., strict=True)` for parallel iteration | `references/04_dictionaries.md` |
| ✅ `dict.get(key, default)` for counters/missing keys | `references/12_data_structures_and_algorithms.md` |
| ✅ `defaultdict` over `setdefault` when you control dict creation | |
| ✅ `bisect` for searching sorted sequences (log time) | |
| ✅ `heapq` for priority queues, `deque` for double-ended queues | |
| ❌ Loop `else` blocks | |
| ❌ 3+ level nested dicts — use dataclass hierarchy instead | |

---

## 🔧 C. Functions & Code Organization (Items 30~47)

| Key Rules | Reference |
|-----------|-----------|
| ✅ Raise exceptions instead of returning `None` | `references/05_functions.md` |
| ✅ `@dataclass` result object for 4+ return values | `references/06_comprehensions_and_generators.md` |
| ✅ Keyword-only args (`*`) for clarity: `def f(x, *, debug=False)` | |
| ✅ `@functools.wraps` on decorators | |
| ✅ Comprehensions over `map`/`filter` | |
| ✅ Generator expressions for large data (lazy) | |
| ✅ `yield from` for composing generators | |
| ❌ More than 2 control subexpressions in comprehensions | |
| ❌ `send`/`throw` on generators (use regular args instead) | |

---

## 🧱 D. Object-Oriented Design (Items 48~66)

| Key Rules | Reference |
|-----------|-----------|
| ✅ Functions as simple hooks (❌ classes for trivial interfaces) | `references/07_classes_and_interfaces.md` |
| ✅ Polymorphism over `isinstance` chains | `references/08_metaclasses_and_attributes.md` |
| ✅ `super().__init__()` for cooperative MRO | |
| ✅ `@dataclass` for data containers | |
| ✅ `@property` over explicit getter/setter | |
| ✅ Descriptors for reusable `@property` logic | |
| ✅ `__init_subclass__` / class decorators before metaclasses | |
| ❌ Metaclasses unless `__init_subclass__` and decorators aren't enough | |

---

## 🛡️ E. Dependability & Debugging (Items 80~91, 108~115)

| Key Rules | Reference |
|-----------|-----------|
| ✅ `try`/`except`/`else`/`finally` — each block has a distinct role | `references/10_robustness.md` |
| ✅ `raise` for external API contracts, `assert` for internal invariants | `references/13_testing_and_debugging.md` |
| ✅ `with` for resource cleanup | |
| ✅ `raise ... from` for exception chaining | |
| ✅ Integration tests over unit tests (Python is dynamic) | |
| ✅ `breakpoint()` (3.7+) for debugging | |
| ✅ `tracemalloc` for memory leak detection | |
| ❌ Bare `except:` — always specify exception types | |
| ❌ `return None` for error signalling | |

---

## 🚀 F. Concurrency, Performance & Collaboration (Items 67~79, 92~99, 116~124)

| Key Rules | Reference |
|-----------|-----------|
| ✅ Threads for blocking I/O, `ProcessPoolExecutor` for CPU | `references/09_concurrency_and_parallelism.md` |
| ✅ `threading.Lock` for shared state in threads | `references/11_performance.md` |
| ✅ `asyncio.run()` entry point (❌ loop manipulation) | `references/14_collaboration.md` |
| ✅ Profile before optimizing (`cProfile`, `timeit`) | |
| ✅ Lazy imports for startup time | |
| ✅ `__slots__` for memory-heavy classes | |
| ✅ Virtual environments (`venv`) for reproducible deps | |
| ✅ Type hints at public API boundaries | |
| ✅ Docstrings on every function, class, module | |
| ❌ `time` module for datetime operations — use `datetime` | |

---

## Quick Scan Checklist (Code Review)

```
[ ] if not x for empty containers?
[ ] enumerate over range(len)?
[ ] zip(..., strict=True) for parallel iteration?
[ ] f-strings?
[ ] 4+ return values → @dataclass?
[ ] None return → raise exception?
[ ] Comprehension control subexpressions ≤ 2?
[ ] isinstance chain → polymorphism?
[ ] getter/setter → @property?
[ ] try/except/else/finally all used correctly?
[ ] Profile before optimize?
[ ] Type hints at public boundaries?
```

---

## How to Use This Skill

When this skill activates (auto-discovered via description matching), the condensed rules above are loaded. For deeper reference, read the corresponding file under `references/`:

- Read `references/05_functions.md` when reviewing function signatures
- Read `references/09_concurrency_and_parallelism.md` when working with threads/asyncio
- Read `references/10_robustness.md` when handling exceptions
- Read `references/13_testing_and_debugging.md` when writing tests

All reference files are plain markdown — read them with `cat` or your file reading tool.

### Relationship to python-expert
This skill provides the **specific 124-item checklist** from Effective Python 3rd Edition. The `sdlc-kit-python-expert` skill covers broader Python philosophy (Zen of Python, type hint strategy, testing philosophy). Use both together: `python-expert` for general Pythonic judgment, `effective-python` for the concrete item-by-item rules.