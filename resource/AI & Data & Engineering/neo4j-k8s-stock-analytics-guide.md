# 📊 Neo4j 기반 주식 데이터 분석 시스템 운영 및 K8s 최적화

## 1. 개요

본 문서는 주식 시장의 복잡한 관계 데이터를 분석하여 인사이트를 도출하기 위한 **Neo4j 그래프 데이터베이스의 내부 아키텍처**를 이해하고, 이를 현대적인 **Kubernetes(K8s) 인프라 환경에서 최적화하여 운영**하기 위한 핵심 지침을 담고 있습니다.

## 2. Neo4j Top-Down 아키텍처 이해

Neo4j는 RDBMS와 달리 관계 탐색(Pointer Chasing)에 특화된 구조를 가집니다.

### 2.1 Connection & Protocol
- 직렬화 오버헤드가 적은 자체 바이너리 프로토콜인 **Bolt**를 사용하여 대량의 스트리밍 데이터를 실시간으로 처리합니다.

### 2.2 Query Engine
- Cypher 쿼리를 파싱하고 플래너(Planner)를 통해 최적의 탐색 경로를 결정합니다.
- ⚠️ 슈퍼 노드(Super Node) 발생 시 탐색 경로 최적화가 무력화되므로 주의가 필요합니다.

### 2.3 Transaction Management
- 메모리에 먼저 쓰고 WAL(Write-Ahead Log)에 기록하여 ACID를 보장합니다.

### 2.4 Memory Management (가장 중요)
- 연산을 위한 **JVM Heap**과 그래프 데이터를 보관하는 **Page Cache (Off-Heap)**로 분리되어 있습니다.

### 2.5 Storage Engine (Native Graph Storage)
- 인덱스 없이 관계의 물리적 메모리 포인터를 직접 따라가는 **Index-Free Adjacency** 방식을 사용하여 압도적인 탐색 속도를 냅니다.

## 3. 핵심 아키텍처: 메모리 관리와 I/O 최적화

대용량 데이터베이스 성능의 핵심은 "디스크 I/O를 어떻게 피하고 메모리를 활용하는가"에 있습니다. 이 지점에서 검색 엔진인 Elasticsearch(ES)와 Neo4j는 서로 다른 접근 방식을 취합니다.

### 3.1 Elasticsearch vs Neo4j의 캐시 구조 비교

| 항목 | Elasticsearch | Neo4j |
|------|--------------|-------|
| 캐시 방식 | OS Page Cache 의존 (mmap) | 자체 Off-Heap Page Cache (Direct I/O) |
| 메모리 계층 | Kernel Space (OS 관리) | User Space (애플리케이션 직접 통제) |
| I/O 특성 | Sequential Scan, Read-Ahead | Random Access, Pointer Chasing |
| 캐시 알고리즘 | OS LRU | Neo4j 자체 캐시 교체 정책 |

**Elasticsearch**는 mmap 시스템 콜을 활용하여 커널 공간의 **OS Page Cache**에 데이터를 올립니다. 텍스트 검색(Lucene)은 순차적 스캔과 미리 읽기가 중요하므로 OS의 캐시 관리 능력을 전적으로 활용하는 것이 유리합니다.

**Neo4j**는 OS Page Cache를 최대한 우회(Direct I/O)하고, Java NIO의 **DirectBuffer(Off-Heap)**를 사용하여 애플리케이션 레벨(User Space)에서 커스텀 페이지 캐시를 직접 통제합니다. 그래프 탐색은 무작위 주소 점프가 일어나므로 OS의 LRU 기반 캐시 알고리즘은 이를 예측하지 못해 캐시 스래싱을 유발하기 때문입니다.

### 3.2 오프힙(Off-Heap) 데이터 처리 파이프라인

검색 요청이 들어왔을 때 데이터를 처리하는 지연 평가(Lazy Evaluation) 메커니즘입니다.

1. **포인터 탐색**: JVM 힙에 객체를 만들지 않고, 오프힙 메모리 주소(포인터)만 참조하여 그래프를 순회합니다.
2. **지연 역직렬화**: 필터링 연산은 오프힙의 바이너리 상태에서 직접 수행하며, 최종적으로 조건에 맞는 소수의 데이터만 JVM Heap 영역으로 가져와 Java 객체로 변환합니다. (GC 부하 최소화)
3. **제로 카피 전송**: 최종 결과는 다시 오프힙 소켓 버퍼를 통해 클라이언트로 직접 전송됩니다.

## 4. Kubernetes (K8s) 환경에서의 운영 및 최적화

K8s 환경에서 Neo4j와 같은 스토리지 워크로드를 운영할 때는 가상화에 따른 제약 사항을 반드시 극복해야 합니다.

### 4.1 메모리 할당 전략과 OOM 방지

K8s의 cgroup은 메모리 제한(Limit)을 엄격하게 관리합니다.

**최적화 지침**: K8s Pod의 `resources.limits.memory`는 **[JVM Heap + Neo4j Page Cache + OS/JVM 오버헤드(1~2GB)]**의 합보다 반드시 커야 합니다. 이 비율이 타이트하면 즉각적인 **OOMKilled**가 발생합니다.

```
# 참고: 메모리 할당 계산
JVM Heap:  8GB (데이터 연산용)
Page Cache: 12GB (그래프 데이터 캐싱용)
OS/JVM 오버헤드: 2GB
--------------------------
K8s limits.memory: ≥ 22GB (최소)
```

### 4.2 스토리지(PVC) 병목 해결

- **문제**: K8s의 네트워크 기반 스토리지(AWS EBS, Ceph 등)는 Neo4j의 무작위 I/O 발생 시 네트워크 지연(Latency)으로 인해 치명적인 쿼리 성능 저하를 유발합니다.
- **최적화 지침**: I/O 성능이 극도로 중요한 주식 데이터 분석 환경에서는 노드의 물리 디스크를 직접 사용하는 **Local PV(Persistent Volume)** 구성을 적극 권장합니다.

### 4.3 리눅스 커널 파라미터 튜닝

| 파라미터 | 권장값 | 설명 |
|---------|--------|------|
| `ulimit -n` (File Descriptor) | 40,000 ~ 65,535 | Neo4j는 수많은 데이터/인덱스 파일 + 소켓 통신 유지 |
| `vm.max_map_count` | 262,144 | ES 사용 시 필수 (mmap 제한) |

> **⚠️ ES의 `allow_mmap: false`**: K8s 서버리스 환경 등에서 커널(`vm.max_map_count`)을 수정할 수 없을 때 ES 구동을 위해 강제로 mmap을 끄는 옵션입니다. 하지만 이는 Doc Values I/O 병목 및 GC 폭발을 야기하여 성능을 절반 이하로 떨어뜨리므로, 분석 환경에서는 반드시 커널을 수정하여 `true`로 사용해야 합니다.

### 4.4 K8s 환경의 숨겨진 성능 손실(10%) 극복 팁

Local PV와 메모리를 완벽히 구성했더라도 다음 세 가지 인프라 오버헤드를 점검해야 합니다.

1. **네트워크 CNI 오버헤드**: 패킷 캡슐화로 인한 지연을 줄이기 위해 필요시 `hostNetwork: true` 고려.
2. **CPU 스로틀링 (CFS Quota)**: K8s의 CPU Limit으로 인한 연산 일시 정지를 막기 위해, Limit을 해제하거나 K8s CPU Manager를 통해 전용 코어(Dedicated Cores) 할당.
3. **NUMA 아키텍처 불일치**: CPU와 메모리의 물리적 위치가 달라 발생하는 지연을 막기 위해 K8s Topology Manager 활용 고려.

---

> 이 문서를 통해 팀 내에서 Neo4j 아키텍처에 대한 공감대를 형성하고, K8s 환경에 완벽하게 튜닝된 강력한 주식 분석 시스템을 완성하시기를 응원합니다!