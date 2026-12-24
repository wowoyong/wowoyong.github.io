---
title: "[코딩 테스트] 2026-12-24 — LRU 캐시"
date: 2026-12-24 09:30:00 +0900
categories: [코딩 테스트]
tags: [coding-test]
---
## 오늘의 문제 선정 이유

> 오늘 Hacker News에 올라온 물류 알고리즘을 소재로, 최근에 조회한 배송 경로를 보관하는 LRU 캐시를 구현해 봅니다.

## 문제 설명

배송 서비스에서 두 물류 거점 사이의 예상 소요 시간을 캐시에 저장합니다. 경로는 **방향이 있는 순서쌍**입니다. 따라서 `1 → 2`와 `2 → 1`은 서로 다른 경로입니다.

캐시는 최대 `capacity`개의 경로를 보관합니다. 다음 두 요청을 처리하는 함수 `solution(capacity, requests)`를 작성하세요.

| 요청 | 동작 | 반환값 |
|---|---|---|
| `["get", 출발지, 도착지]` | 경로가 있으면 가장 최근에 사용한 경로로 옮깁니다. | 저장된 소요 시간. 경로가 없으면 `-1` |
| `["put", 출발지, 도착지, 소요시간]` | 소요 시간을 저장하거나 갱신합니다. 해당 경로를 가장 최근에 사용한 경로로 옮깁니다. | 경로를 퇴출했다면 퇴출한 경로의 `[출발지, 도착지]`. 그 외에는 `[]` |

캐시가 가득 찬 상태에서 **새 경로를 저장할 때만** 가장 오랫동안 사용하지 않은 경로를 퇴출합니다. `get`에 실패하면 사용 순서는 그대로입니다.

모든 요청의 반환값을 처리 순서대로 배열에 담아 반환하세요. `get`과 `put`은 각각 평균 `O(1)` 시간에 처리해야 합니다.

## 입출력 예시

```
입력: capacity = 2, requests = [["put", 1, 2, 8], ["put", 2, 1, 11], ["get", 1, 2], ["put", 1, 3, 5], ["get", 2, 1]]
출력: [[], [], 8, [2, 1], -1]
설명: 세 번째 요청에서 1 → 2를 조회합니다. 이제 가장 오래된 경로는 2 → 1입니다. 네 번째 요청에서 이 경로를 퇴출하므로 마지막 조회는 실패합니다.
```

```
입력: capacity = 2, requests = [["put", 3, 4, 7], ["put", 4, 5, 9], ["put", 3, 4, 0], ["get", 8, 9], ["put", 5, 6, 4], ["get", 3, 4]]
출력: [[], [], [], -1, [4, 5], 0]
설명: 세 번째 요청은 3 → 4의 값을 0으로 갱신하고 사용 순서도 바꿉니다. 네 번째 요청은 순서에 영향을 주지 않습니다. 따라서 다섯 번째 요청에서 4 → 5가 퇴출됩니다.
```

## 제약 조건

- `1 ≤ capacity ≤ 100,000`
- `1 ≤ requests`의 길이 `≤ 200,000`
- 출발지와 도착지는 `1` 이상 `1,000,000` 이하의 서로 다른 정수입니다.
- 소요 시간은 `0` 이상 `1,000,000` 이하의 정수입니다.
- 모든 요청은 주어진 형식을 따릅니다. 캐시는 처음에 비어 있습니다.
- 시간 제한은 3초입니다.

## 풀이 접근법

### 핵심 아이디어

조회한 경로는 사용 순서의 중간에 있을 수 있습니다. **해시 맵**에 경로별 노드 위치를 저장하면 그 노드를 바로 찾을 수 있고, **이중 연결 리스트**를 쓰면 양옆의 연결만 바꿔 노드를 맨 뒤로 옮길 수 있습니다. 가장 오래된 경로는 항상 맨 앞에 있으므로 퇴출할 때도 탐색이 필요 없습니다.

### 단계별 풀이 과정

1. 리스트 양끝에 더미 노드 `head`와 `tail`을 둡니다. `head.next`는 가장 오래된 경로이고, `tail.prev`는 가장 최근 경로입니다. 비어 있을 때는 두 더미 노드를 직접 연결합니다.
2. `get`은 `(출발지, 도착지)`로 해시 맵을 조회합니다. 노드가 없으면 `-1`을 반환합니다. 있으면 노드를 현재 위치에서 떼어 `tail` 바로 앞으로 옮기고 소요 시간을 반환합니다.
3. `put`으로 기존 경로를 갱신하면 같은 노드의 값을 바꾸고 `tail` 바로 앞으로 옮깁니다. 경로 수가 그대로이므로 `[]`를 반환합니다.
4. `put`으로 새 경로를 저장할 때 캐시가 가득 찼다면 `head.next`를 리스트와 해시 맵에서 모두 제거합니다. 새 노드를 `tail` 바로 앞에 넣고 해시 맵에 등록합니다. 마지막으로 퇴출한 경로 또는 `[]`를 반환합니다.

## 코드 풀이

### Python

```python
class Node:
    def __init__(self, key=None, duration=0):
        self.key = key
        self.duration = duration
        self.prev = None
        self.next = None


def solution(capacity, requests):
    nodes = {}
    head, tail = Node(), Node()
    head.next = tail
    tail.prev = head
    results = []

    def detach(node):
        # 양옆 노드를 서로 연결해 현재 노드를 떼어 낸다.
        node.prev.next = node.next
        node.next.prev = node.prev

    def append_recent(node):
        # 가장 최근 위치는 항상 tail 바로 앞이다.
        last = tail.prev
        last.next = node
        node.prev = last
        node.next = tail
        tail.prev = node

    for request in requests:
        operation, start, end = request[:3]
        key = (start, end)
        node = nodes.get(key)

        if operation == "get":
            if node is None:
                results.append(-1)
            else:
                detach(node)
                append_recent(node)
                results.append(node.duration)
            continue

        duration = request[3]
        evicted = []
        if node is None:
            if len(nodes) == capacity:
                oldest = head.next
                detach(oldest)
                del nodes[oldest.key]
                evicted = list(oldest.key)

            node = Node(key, duration)
            nodes[key] = node
        else:
            node.duration = duration
            detach(node)

        append_recent(node)
        results.append(evicted)

    return results
```

### JavaScript

```javascript
class Node {
    constructor(start = 0, end = 0, duration = 0) {
        this.start = start;
        this.end = end;
        this.duration = duration;
        this.prev = null;
        this.next = null;
    }
}

function solution(capacity, requests) {
    const nodes = new Map();
    const head = new Node();
    const tail = new Node();
    head.next = tail;
    tail.prev = head;
    const results = [];

    // 구분자를 넣어 (1, 23)과 (12, 3)을 구별한다.
    function routeKey(start, end) {
        return `${start},${end}`;
    }

    function detach(node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    function appendRecent(node) {
        // 가장 최근 위치는 항상 tail 바로 앞이다.
        const last = tail.prev;
        last.next = node;
        node.prev = last;
        node.next = tail;
        tail.prev = node;
    }

    for (const [operation, start, end, duration] of requests) {
        const key = routeKey(start, end);
        let node = nodes.get(key);

        if (operation === "get") {
            if (node === undefined) {
                results.push(-1);
            } else {
                detach(node);
                appendRecent(node);
                results.push(node.duration);
            }
            continue;
        }

        let evicted = [];
        if (node === undefined) {
            if (nodes.size === capacity) {
                const oldest = head.next;
                detach(oldest);
                nodes.delete(routeKey(oldest.start, oldest.end));
                evicted = [oldest.start, oldest.end];
            }

            node = new Node(start, end, duration);
            nodes.set(key, node);
        } else {
            node.duration = duration;
            detach(node);
        }

        appendRecent(node);
        results.push(evicted);
    }

    return results;
}
```

## 시간·공간 복잡도

- **시간 복잡도**: 요청당 평균 `O(1)`, 요청 `N`개에 평균 `O(N)` — 거점 번호의 자릿수는 제한되어 있고, 각 요청은 해시 맵 연산과 일정한 횟수의 연결 변경으로 끝납니다.
- **공간 복잡도**: 캐시에 `O(min(N, capacity))`, 반환 배열을 포함하면 `O(N)` — 해시 맵과 리스트는 같은 노드를 참조하고, 요청마다 결과 하나를 저장합니다.

## 틀리기 쉬운 포인트

- 기존 경로인지 먼저 확인하세요. 캐시가 가득 찼다는 이유만으로 먼저 퇴출하면 `put`으로 값만 갱신할 때도 다른 경로가 사라집니다.
- 조회 성공 여부는 노드의 존재로 판단하세요. 소요 시간 `0`도 유효한 값입니다.
- JavaScript에서 매번 새로 만든 `[start, end]` 배열을 `Map`의 키로 쓰면 같은 경로를 찾을 수 없습니다. 배열은 객체 참조로 비교하므로 두 정수를 구분자로 연결한 문자열 키를 사용합니다.

## 유사 문제 패턴

- **최근에 연 문서 목록** — 문서 ID로 기존 노드를 찾아 맨 앞으로 옮깁니다. 보관 한도를 넘기면 맨 뒤의 문서를 제거합니다.
- **취소할 수 있는 작업 대기열** — 작업 ID로 노드를 찾아 대기열 중간에서도 즉시 취소합니다. 다음에 실행할 작업은 대기열 맨 앞에서 꺼냅니다.