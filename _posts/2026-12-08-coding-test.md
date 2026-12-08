---
title: "[코딩 테스트] 2026-12-08 — K개 정렬 리스트 병합"
date: 2026-12-08 09:30:00 +0900
categories: [코딩 테스트]
tags: [coding-test, heap]
---
## 오늘의 문제 선정 이유

> 물류 알고리즘에 대한 관심을 바탕으로, 여러 물류센터의 출고 일정을 하나로 합치는 문제를 골랐습니다.

## 문제 설명

물류센터 `K`곳이 각각 출고 일정을 단일 연결 리스트로 보냅니다. 각 노드에는 출고 시각 `time`과 상자 수 `boxes`가 들어 있습니다. 센터별 일정은 `time`의 오름차순이며, 한 센터에서 같은 시각에 여러 출고를 예약할 수 있습니다.

각 리스트의 첫 노드를 담은 배열 `heads`가 주어집니다. 모든 일정을 합쳐 **출고 시각마다 노드가 정확히 하나인 연결 리스트**를 반환하세요. 각 노드의 `boxes`는 해당 시각에 모든 센터가 출고할 상자 수의 합입니다. 결과는 시각이 빠른 순서로 연결해야 합니다.

입력 노드를 결과에 재사용해도 됩니다. 출고 일정이 하나도 없으면 빈 리스트의 첫 노드인 `None` 또는 `null`을 반환하세요.

## 입출력 예시

예시에서 `[시각, 상자 수]`는 노드 하나를 뜻합니다. 연결 리스트는 읽기 쉽도록 배열로 표시합니다.

```
입력: heads = [[[10, 3], [10, 2], [30, 4]], [[10, 5], [20, 1]], []]
출력: [[10, 10], [20, 1], [30, 4]]
설명: 시각 10에는 첫 번째 센터가 3 + 2상자, 두 번째 센터가 5상자를 출고합니다.
```

```
입력: heads = [[[2, 4], [9, 1]], [[1, 3], [9, 7]], [[4, 2]]]
출력: [[1, 3], [2, 4], [4, 2], [9, 8]]
설명: 첫 출고는 두 번째 센터의 시각 1입니다. 마지막 시각 9의 두 일정은 8상자로 합칩니다.
```

```
입력: heads = [[], []]
출력: []
설명: 두 센터 모두 출고 일정이 없습니다.
```

## 제약 조건

- 센터 수 `K`는 `1` 이상 `10,000` 이하입니다.
- 모든 리스트의 노드 수를 합친 `N`은 `0` 이상 `200,000` 이하입니다.
- `time`은 `0` 이상 `10^9` 이하인 정수입니다.
- 입력 노드의 `boxes`는 `1` 이상 `10^6` 이하인 정수입니다.
- 각 입력 노드는 한 리스트에만 속합니다.
- 시간 제한은 3초입니다.

## 풀이 접근법

### 핵심 아이디어

각 리스트가 이미 정렬되어 있으므로, 전체에서 가장 이른 출고는 각 센터의 첫 미처리 노드 중 하나입니다. 이 후보들만 최소 힙에 넣으면 매번 `K`개 센터를 전부 확인할 필요가 없습니다. 힙에서 꺼낸 시각은 앞서 꺼낸 시각보다 작아질 수 없으므로, 같은 시각의 물량은 결과의 마지막 노드에 바로 더할 수 있습니다.

### 단계별 풀이 과정

1. 비어 있지 않은 리스트에서 첫 노드를 하나씩 모읍니다. 이 노드들로 `time`을 기준으로 하는 최소 힙을 만듭니다.
2. 힙의 루트가 가리키는 노드를 선택합니다. 그 노드에 후속 노드가 있으면 루트를 후속 노드로 교체합니다. 후속 노드가 없으면 루트를 제거합니다.
3. 선택한 노드의 `next`를 끊습니다. 결과의 마지막 노드와 시각이 같으면 `boxes`만 더합니다. 시각이 다르거나 결과가 비어 있으면 선택한 노드를 결과 뒤에 연결합니다.
4. 힙이 빌 때까지 반복하고 결과의 첫 노드를 반환합니다. 코드에서는 더미 노드를 두어 첫 노드도 같은 방식으로 연결합니다.

## 코드 풀이

### Python

```python
import heapq


class ListNode:
    def __init__(self, time, boxes, next=None):
        self.time = time
        self.boxes = boxes
        self.next = next


def merge_schedules(heads):
    # 시각이 같으면 센터 번호로 비교하므로 노드 객체를 비교하지 않는다.
    heap = [
        (head.time, center, head)
        for center, head in enumerate(heads)
        if head is not None
    ]
    heapq.heapify(heap)

    dummy = ListNode(-1, 0)
    tail = dummy

    while heap:
        _, center, node = heap[0]
        successor = node.next

        if successor is None:
            heapq.heappop(heap)
        else:
            heapq.heapreplace(heap, (successor.time, center, successor))

        # 기존 리스트의 뒷부분이 결과에 그대로 붙지 않도록 한다.
        node.next = None
        if tail.time == node.time:
            tail.boxes += node.boxes
        else:
            tail.next = node
            tail = node

    return dummy.next
```

### JavaScript

```javascript
class ListNode {
  constructor(time, boxes, next = null) {
    this.time = time;
    this.boxes = boxes;
    this.next = next;
  }
}

// 부모를 더 이른 자식과 교환하며 최소 힙 순서를 복구한다.
function siftDown(heap, index) {
  while (2 * index + 1 < heap.length) {
    let child = 2 * index + 1;
    const right = child + 1;

    if (right < heap.length && heap[right].time < heap[child].time) {
      child = right;
    }
    if (heap[index].time <= heap[child].time) break;

    [heap[index], heap[child]] = [heap[child], heap[index]];
    index = child;
  }
}

function mergeSchedules(heads) {
  const heap = heads.filter((head) => head != null);

  // 마지막 부모부터 루트까지 처리해 초기 힙을 만든다.
  for (let i = Math.floor(heap.length / 2) - 1; i >= 0; i--) {
    siftDown(heap, i);
  }

  const dummy = new ListNode(-1, 0);
  let tail = dummy;

  while (heap.length > 0) {
    const node = heap[0];

    if (node.next !== null) {
      heap[0] = node.next;
    } else {
      const last = heap.pop();
      if (heap.length > 0) heap[0] = last;
    }
    if (heap.length > 0) siftDown(heap, 0);

    // 후속 노드를 힙에 넘긴 뒤 기존 연결을 끊는다.
    node.next = null;
    if (tail.time === node.time) {
      tail.boxes += node.boxes;
    } else {
      tail.next = node;
      tail = node;
    }
  }

  return dummy.next;
}
```

## 시간·공간 복잡도

- **시간 복잡도**: `O(K + N log(K + 1))` — 초기 힙 구성에 `O(K)`가 들고, 노드 `N`개를 각각 한 번씩 처리합니다.
- **공간 복잡도**: `O(K)` — 힙에는 센터마다 최대 한 노드만 들어갑니다. 결과에는 기존 노드를 재사용합니다.

## 틀리기 쉬운 포인트

- 같은 센터에서도 같은 시각이 연속될 수 있습니다. 노드를 하나 처리할 때마다 후속 노드를 후보에 넣어야 같은 시각의 물량이 빠지지 않습니다.
- 입력 노드를 재사용할 때는 기존 `next`를 끊는 순서가 중요합니다. 먼저 끊으면 후속 일정을 잃고, 그대로 두면 이미 합산한 노드가 결과의 끝에 남을 수 있습니다.
- 같은 시각의 후보가 여러 개일 때 Python 힙에 `(time, node)`를 넣으면 `ListNode`끼리 비교하다가 오류가 납니다. 힙에 센터별 후보가 하나뿐이므로 센터 번호를 두 번째 비교 기준으로 쓰면 됩니다.

## 유사 문제 패턴

- **서버 로그 통합** — 서버별로 시간순인 로그를 합칠 때, 서버마다 다음 로그 하나만 힙에 넣습니다.
- **여러 피드에서 최신 글 `M`개 조회** — 각 피드가 최신순이면 최대 힙으로 가장 최근 글을 꺼냅니다. 글을 `M`개 모으면 탐색을 끝낼 수 있습니다.
- **정렬된 파일 병합** — 파일마다 한 줄씩만 읽어 후보로 유지합니다. 가장 작은 값을 출력한 파일에서만 다음 줄을 읽습니다.