---
title: "[코딩 테스트] 2026-12-19 — Union-Find (유니온 파인드)"
date: 2026-12-19 09:30:00 +0900
categories: [코딩 테스트]
tags: [coding-test, array, sort]
---
## 오늘의 문제 선정 이유

> 오늘 소개된 Nextmv의 물류 알고리즘에서 착안해, 차량 무게에 따라 배송망이 몇 개의 권역으로 나뉘는지 Union-Find로 구해 봅니다.

## 문제 설명

물류 회사가 새 배송 차량을 도입하려고 합니다. 물류 거점은 `1`번부터 `n`번까지 있고, 거점을 잇는 양방향 도로마다 통행 가능한 차량의 최대 무게가 정해져 있습니다.

차량은 자신의 무게가 도로의 제한 무게 **이하**일 때 그 도로를 지날 수 있습니다. 여러 도로를 거쳐서라도 서로 오갈 수 있는 거점들은 하나의 배송 권역입니다. 이용할 수 있는 도로가 없는 거점도 권역 하나로 셉니다.

함수 `solution(n, roads, weights)`를 작성하세요. `roads`의 각 원소 `[a, b, limit]`는 거점 `a`와 `b`를 잇는 도로의 제한 무게가 `limit`이라는 뜻입니다. `weights`에 담긴 각 차량 무게에 대해 배송 권역 수를 구하고, **차량 무게가 입력된 순서대로** 배열에 담아 반환하세요.

## 입출력 예시

```
입력: n = 6, roads = [[1, 2, 8], [2, 3, 5], [1, 3, 5], [3, 4, 5], [4, 5, 3]], weights = [5, 9, 3, 8]
출력: [3, 6, 2, 5]
설명: 무게가 5이면 권역은 {1, 2, 3, 4}, {5}, {6}이다.
      무게가 9이면 어느 도로도 이용할 수 없어 권역이 6개다.
      무게가 3이면 1번부터 5번까지 연결되어 권역이 2개다.
      무게가 8이면 1번과 2번만 연결되어 권역이 5개다.
```

```
입력: n = 4, roads = [[1, 2, 7], [1, 2, 4], [3, 4, 4]], weights = [4, 7, 4]
출력: [2, 3, 2]
설명: 무게가 4이면 세 도로를 모두 이용할 수 있다. 1번과 2번 사이에 도로가 두 개 있어도 권역은 {1, 2}, {3, 4} 두 개다.
      무게가 7이면 {1, 2}, {3}, {4} 세 권역이다.
```

## 제약 조건

- 거점 수 `n`은 1 이상 200,000 이하입니다.
- 도로 수 `m`은 0 이상 200,000 이하입니다.
- 차량 수 `q`는 1 이상 200,000 이하입니다.
- 거점 번호 `a`, `b`는 1 이상 `n` 이하이며 서로 다릅니다. 같은 두 거점을 잇는 도로가 여러 개일 수 있습니다.
- 제한 무게와 차량 무게는 1 이상 1,000,000,000 이하의 정수입니다.
- 시간 제한은 4초입니다.

## 풀이 접근법

### 핵심 아이디어

무거운 차량이 지날 수 있는 도로는 더 가벼운 차량도 지날 수 있습니다. 따라서 차량을 무거운 순서로 처리하면, 앞에서 만든 배송망에 새로 통행할 수 있는 도로만 추가하면 됩니다. Union-Find로 도로 양 끝의 소속 권역을 확인하면 서로 다른 두 권역이 합쳐질 때만 권역 수를 1 줄일 수 있습니다.

### 단계별 풀이 과정

1. 처음에는 각 거점이 자기 자신을 대표하는 권역입니다. 권역 수를 `n`으로 두고 각 권역의 크기를 1로 설정합니다.
2. 도로를 제한 무게가 큰 순서로 정렬합니다. 차량은 원래 입력 순서를 복원할 수 있도록 인덱스를 무게 내림차순으로 정렬합니다.
3. 가장 무거운 차량부터 처리합니다. 아직 확인하지 않은 첫 도로부터 시작해, 제한 무게가 현재 차량 무게 이상인 도로를 모두 추가합니다.
4. 도로를 추가할 때 `find`로 양 끝 거점의 대표를 찾습니다. 대표가 다르면 작은 권역의 대표를 큰 권역의 대표 아래에 연결하고 권역 수를 1 줄입니다. 대표가 같으면 이미 서로 오갈 수 있으므로 권역 수를 유지합니다.
5. 현재 권역 수를 해당 차량의 원래 인덱스에 기록합니다. 다음 차량은 직전에 멈춘 도로부터 이어서 확인합니다.

## 코드 풀이

### Python

```python
def solution(n, roads, weights):
    parent = list(range(n + 1))
    size = [1] * (n + 1)

    def find(node):
        while node != parent[node]:
            # 조부모를 직접 가리키게 해 다음 탐색 경로를 줄인다.
            parent[node] = parent[parent[node]]
            node = parent[node]
        return node

    def union(a, b):
        root_a = find(a)
        root_b = find(b)
        if root_a == root_b:
            return False

        # 작은 권역을 큰 권역에 붙인다.
        if size[root_a] < size[root_b]:
            root_a, root_b = root_b, root_a
        parent[root_b] = root_a
        size[root_a] += size[root_b]
        return True

    sorted_roads = sorted(roads, key=lambda road: road[2], reverse=True)
    vehicle_order = sorted(
        range(len(weights)), key=lambda i: weights[i], reverse=True
    )

    answer = [0] * len(weights)
    components = n
    road_index = 0

    for i in vehicle_order:
        weight = weights[i]
        while road_index < len(sorted_roads):
            a, b, limit = sorted_roads[road_index]
            if limit < weight:
                break
            if union(a, b):
                components -= 1
            road_index += 1

        # 답은 차량이 입력된 위치에 기록한다.
        answer[i] = components

    return answer
```

### JavaScript

```javascript
function solution(n, roads, weights) {
  const parent = Array.from({ length: n + 1 }, (_, i) => i);
  const size = Array(n + 1).fill(1);

  function find(node) {
    while (node !== parent[node]) {
      // 조부모를 직접 가리키게 해 다음 탐색 경로를 줄인다.
      parent[node] = parent[parent[node]];
      node = parent[node];
    }
    return node;
  }

  function union(a, b) {
    let rootA = find(a);
    let rootB = find(b);
    if (rootA === rootB) return false;

    // 작은 권역을 큰 권역에 붙인다.
    if (size[rootA] < size[rootB]) {
      [rootA, rootB] = [rootB, rootA];
    }
    parent[rootB] = rootA;
    size[rootA] += size[rootB];
    return true;
  }

  const sortedRoads = [...roads].sort((a, b) => b[2] - a[2]);
  const vehicleOrder = weights.map((_, i) => i);
  vehicleOrder.sort((a, b) => weights[b] - weights[a]);

  const answer = Array(weights.length);
  let components = n;
  let roadIndex = 0;

  for (const i of vehicleOrder) {
    const weight = weights[i];
    while (roadIndex < sortedRoads.length) {
      const [a, b, limit] = sortedRoads[roadIndex];
      if (limit < weight) break;
      if (union(a, b)) components--;
      roadIndex++;
    }

    // 답은 차량이 입력된 위치에 기록한다.
    answer[i] = components;
  }

  return answer;
}
```

## 시간·공간 복잡도

- **시간 복잡도**: `O(n + m log m + q log q + m α(n))` — 거점을 초기화하고 도로와 차량을 각각 정렬합니다. 도로마다 최대 한 번 합치기를 시도합니다. `α(n)`은 역 아커만 함수로, 주어진 범위에서는 사실상 상수입니다.
- **공간 복잡도**: `O(n + m + q)` — 부모와 권역 크기 배열, 정렬한 도로 목록, 차량 인덱스와 결과 배열을 저장합니다.

## 틀리기 쉬운 포인트

- 제한 무게와 차량 무게가 같아도 통행할 수 있습니다. 같은 제한 무게를 가진 도로를 모두 처리한 뒤 권역 수를 기록하세요.
- 도로 하나를 추가할 때마다 권역 수가 줄어들지는 않습니다. 첫 번째 예시에서 `1–2`와 `2–3`이 이미 연결된 뒤에는 `1–3`을 추가해도 세 거점은 같은 권역입니다.
- 도로에 한 번도 등장하지 않는 거점도 세어야 합니다. 권역 수를 `n`에서 시작하면 도로가 하나도 없는 입력도 처리할 수 있습니다.

## 유사 문제 패턴

- **시점별 통신망 수** — 회선 개통일과 조회 날짜를 오름차순으로 정렬합니다. 해당 날짜까지 개통한 회선을 합치면 그날의 독립 통신망 수를 구할 수 있습니다.
- **예산별 이동 가능 여부** — 도로별 통행료와 차량별 허용 통행료를 오름차순으로 정렬합니다. 허용 금액 이하인 도로를 합친 뒤 출발지와 목적지의 대표가 같은지 확인합니다.