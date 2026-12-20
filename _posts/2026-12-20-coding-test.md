---
title: "[코딩 테스트] 2026-12-20 — 최소 공통 조상 (LCA)"
date: 2026-12-20 09:30:00 +0900
categories: [코딩 테스트]
tags: [coding-test, array]
---
## 오늘의 문제 선정 이유

> 물류 경로 최적화에 대한 오늘의 관심을 바탕으로, 두 화물의 운송 경로가 처음 합쳐지는 거점을 찾는 문제를 골랐습니다.

## 문제 설명

물류 회사에는 `1`번부터 `N`번까지 거점이 있습니다. `1`번은 중앙 물류 센터입니다. 다른 거점에는 각각 다음 거점으로 향하는 운송 구간이 하나씩 있습니다. 화물은 이 구간을 따라 중앙 물류 센터까지 이동합니다.

운송 담당자는 두 화물을 어느 거점부터 함께 운송할 수 있는지 알고 싶습니다. 각 조회에는 두 화물의 출발 거점 `a`, `b`가 주어집니다. 조회마다 다음 두 값을 구하세요.

- 두 화물의 경로가 처음 만나는 **합류 거점 번호**
- 각 화물이 출발지에서 합류 거점까지 지나가는 **운송 구간 수의 합**

출발 거점도 경로에 포함됩니다. 한 화물이 합류 거점에서 출발한다면 그 화물이 합류 전까지 지나는 구간은 `0`개입니다. 도착 시각은 고려하지 않습니다.

함수 `solution(parent, queries)`를 작성하세요. `parent[i - 1]`은 `i`번 거점의 다음 거점 번호입니다. 중앙 물류 센터에는 다음 거점이 없으므로 `parent[0]`은 `0`입니다. 조회 순서대로 `[합류 거점 번호, 구간 수의 합]`을 배열에 담아 반환하세요.

## 입출력 예시

```
입력: parent = [0, 1, 1, 2, 2, 3, 4], queries = [[7, 5], [5, 6]]
출력: [[2, 3], [1, 4]]
설명: 7 → 4 → 2와 5 → 2는 2번에서 합류합니다. 구간 수는 2 + 1 = 3입니다.
      5 → 2 → 1과 6 → 3 → 1은 1번에서 합류합니다. 구간 수는 2 + 2 = 4입니다.
```

```
입력: parent = [0, 1, 2, 3], queries = [[2, 4], [3, 3]]
출력: [[2, 2], [3, 0]]
설명: 2번 화물은 출발지에서 기다리고, 4번 화물만 4 → 3 → 2로 이동합니다.
      두 화물이 모두 3번에서 출발하면 바로 합류하므로 구간 수는 0입니다.
```

## 제약 조건

- 거점 수 `N = len(parent)`는 `1` 이상 `100,000` 이하입니다.
- 조회 수 `Q = len(queries)`는 `1` 이상 `100,000` 이하입니다.
- `2 ≤ i ≤ N`일 때 `1 ≤ parent[i - 1] < i`입니다. 다음 거점은 항상 현재 거점보다 번호가 작습니다.
- 각 조회 `[a, b]`는 `1 ≤ a, b ≤ N`을 만족합니다.
- 시간 제한은 3초, 메모리 제한은 512MB입니다.

## 풀이 접근법

### 핵심 아이디어

중앙 물류 센터를 루트로 보면, 두 경로의 첫 합류점은 두 출발 거점의 가장 깊은 공통 조상인 LCA입니다. 일렬로 연결된 거점에서 부모를 한 칸씩 따라가면 조회 한 번에 최대 `N - 1`번 이동해야 합니다. 거점 구조는 모든 조회에서 같으므로, `1, 2, 4, 8, …`칸 위의 조상을 미리 저장하는 이진 리프팅을 쓰면 조회당 `O(log N)`에 합류점을 찾을 수 있습니다.

### 단계별 풀이 과정

1. **깊이를 계산합니다.** 루트의 깊이는 `0`입니다. 부모 번호가 자식 번호보다 작으므로 `2`번부터 번호순으로 `depth[node] = depth[parent[node - 1]] + 1`을 계산할 수 있습니다.
2. **조상 표를 만듭니다.** `up[k][node]`에 `node`에서 `2^k`칸 위의 조상을 저장합니다. `2^k`칸 이동은 `2^(k-1)`칸 이동 두 번과 같습니다. 루트에서 더 올라가면 루트에 머무르도록 설정합니다.
3. **두 거점의 깊이를 맞춥니다.** 깊이 차이를 이진수로 보고, 비트가 켜진 거리만큼 더 깊은 거점을 올립니다. 예를 들어 깊이 차이가 `5`이면 `4`칸과 `1`칸을 올립니다. 이때 두 거점이 같아지면 그곳이 합류점입니다.
4. **합류점 바로 아래까지 올라갑니다.** 가장 큰 `k`부터 확인합니다. 두 거점의 `2^k`칸 위 조상이 서로 다르면, 그 높이에서도 두 경로는 아직 만나지 않았으므로 둘 다 올립니다. 조상이 같으면 그 이동은 건너뛰고 더 짧은 거리를 확인합니다. 이 과정이 끝나면 두 거점은 합류점의 서로 다른 자식이므로 바로 위 부모가 답입니다.
5. **원래 출발지를 기준으로 구간 수를 계산합니다.** 출발지 `a`에서 합류점 `c`까지의 구간 수는 `depth[a] - depth[c]`입니다. 두 화물의 구간 수를 더하면 `depth[a] + depth[b] - 2 * depth[c]`입니다.

## 코드 풀이

### Python

```python
def solution(parent, queries):
    n = len(parent)
    levels = n.bit_length()
    depth = [0] * (n + 1)

    # 표의 인덱스를 거점 번호와 맞추고, 루트의 부모는 루트로 둔다.
    up = [[0] + parent]
    up[0][1] = 1

    for node in range(2, n + 1):
        depth[node] = depth[up[0][node]] + 1

    for _ in range(1, levels):
        prev = up[-1]
        up.append([prev[prev[node]] for node in range(n + 1)])

    def lca(a, b):
        if depth[a] < depth[b]:
            a, b = b, a

        # 깊이 차이에 포함된 거리만큼 a를 올린다.
        diff = depth[a] - depth[b]
        for k in range(levels):
            if diff & (1 << k):
                a = up[k][a]

        if a == b:
            return a

        # 서로 다른 조상에 도착할 때만 두 거점을 함께 올린다.
        for k in range(levels - 1, -1, -1):
            if up[k][a] != up[k][b]:
                a = up[k][a]
                b = up[k][b]

        return up[0][a]

    result = []
    for a, b in queries:
        hub = lca(a, b)
        distance = depth[a] + depth[b] - 2 * depth[hub]
        result.append([hub, distance])

    return result
```

### JavaScript

```javascript
function solution(parent, queries) {
    const n = parent.length;
    const levels = Math.floor(Math.log2(n)) + 1;
    const depth = new Int32Array(n + 1);
    const up = Array.from({ length: levels }, () => new Int32Array(n + 1));

    // 루트에서 더 올라가면 루트에 머무른다.
    up[0][1] = 1;
    for (let node = 2; node <= n; node++) {
        up[0][node] = parent[node - 1];
        depth[node] = depth[up[0][node]] + 1;
    }

    for (let k = 1; k < levels; k++) {
        const prev = up[k - 1];
        for (let node = 1; node <= n; node++) {
            up[k][node] = prev[prev[node]];
        }
    }

    function lca(a, b) {
        if (depth[a] < depth[b]) {
            [a, b] = [b, a];
        }

        // 깊이 차이에 포함된 거리만큼 a를 올린다.
        const diff = depth[a] - depth[b];
        for (let k = 0; k < levels; k++) {
            if ((diff & (1 << k)) !== 0) {
                a = up[k][a];
            }
        }

        if (a === b) {
            return a;
        }

        // 합류점을 지나치지 않도록 조상이 다를 때만 이동한다.
        for (let k = levels - 1; k >= 0; k--) {
            if (up[k][a] !== up[k][b]) {
                a = up[k][a];
                b = up[k][b];
            }
        }

        return up[0][a];
    }

    return queries.map(([a, b]) => {
        const hub = lca(a, b);
        const distance = depth[a] + depth[b] - 2 * depth[hub];
        return [hub, distance];
    });
}
```

## 시간·공간 복잡도

- **시간 복잡도**: `O((N + Q) log N)` — 조상 표를 만드는 데 `O(N log N)`, 조회 한 번에 `O(log N)`이 걸립니다.
- **공간 복잡도**: `O(N log N + Q)` — 조상 표와 깊이 배열을 저장하고, 조회마다 결과 한 쌍을 반환합니다.

## 틀리기 쉬운 포인트

- **깊이를 맞춘 직후 두 거점이 같은지 확인하세요.** 이 검사를 빠뜨리면 `[2, 4]`처럼 한 출발지가 다른 출발지의 조상일 때 합류점의 부모를 반환할 수 있습니다.
- **합류점의 깊이는 두 번 빼야 합니다.** 두 출발지의 깊이에는 합류점에서 루트까지의 구간이 각각 한 번씩 들어 있습니다.
- **입력 배열과 조상 표의 인덱스를 구분하세요.** `node`의 부모는 입력에서 `parent[node - 1]`, 조상 표에서 `up[0][node]`입니다.

## 유사 문제 패턴

- **파일 트리의 공통 상위 디렉터리 찾기** — 두 파일을 모두 포함하는 가장 깊은 디렉터리가 두 파일의 LCA입니다.
- **가중치 트리에서 두 지점 사이의 거리 구하기** — 깊이와 함께 루트까지의 누적 거리를 저장합니다. 두 지점의 누적 거리 합에서 LCA의 누적 거리를 두 번 빼면 됩니다.
- **조직도에서 `K`단계 위 관리자 찾기** — 같은 조상 표를 사용해 `K`의 이진수에서 켜진 비트에 해당하는 거리만큼 올라갑니다.