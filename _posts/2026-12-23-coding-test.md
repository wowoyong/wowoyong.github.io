---
title: "[코딩 테스트] 2026-12-23 — 단어 사다리"
date: 2026-12-23 09:30:00 +0900
categories: [코딩 테스트]
tags: [coding-test, queue, bfs]
---
## 오늘의 문제 선정 이유

> 물류 경로 최적화에서 쓰이는 ‘필수 경유지’ 조건을 단어 사다리에 적용해, BFS에서 무엇을 방문 상태로 기록해야 하는지 연습합니다.

## 문제 설명

물류 창고의 라벨 장비는 한 번에 코드 한 글자만 바꿀 수 있습니다. 출발 코드를 목표 코드로 바꾸는 동안, 검수용 코드 중 하나를 적어도 한 번 사용해야 합니다.

함수 `minChanges(words, checkpoints, start, target)`을 작성하세요. `words`는 장비가 표시할 수 있는 코드 목록이고, `checkpoints`는 그중 검수용으로 지정된 코드 목록입니다.

- 한 번 변환할 때 정확히 한 위치의 글자를 바꿉니다. 변환 결과는 `words`에 있어야 합니다.
- 출발 코드나 목표 코드도 검수용이면 검수를 거친 것으로 봅니다.
- 같은 코드를 여러 번 사용할 수 있습니다. 검수 전에 목표 코드에 도달했다면 다른 코드로 이동한 뒤 돌아올 수 있습니다.

검수를 거친 상태로 목표 코드에 도달하는 최소 변환 횟수를 반환하세요. 가능한 경로가 없으면 `-1`을 반환하세요.

## 입출력 예시

```
입력: words = ["cold", "sold", "cord", "card", "ward", "warm"], checkpoints = ["sold"], start = "cold", target = "warm"
출력: 6
설명: cold → sold → cold → cord → card → ward → warm. 검수 코드 sold에서 나가는 유일한 방법은 cold로 돌아가는 것입니다.
```

```
입력: words = ["aaa", "aab", "abb"], checkpoints = ["abb"], start = "aaa", target = "aab"
출력: 3
설명: aaa → aab → abb → aab. 첫 번째 aab에서는 아직 검수를 거치지 않았습니다.
```

```
입력: words = ["cat", "cot", "dog"], checkpoints = ["dog"], start = "cat", target = "cot"
출력: -1
설명: cat에서 cot으로 바로 갈 수 있지만, 어느 쪽에서도 검수 코드 dog로 갈 수 없습니다.
```

## 제약 조건

- 코드 개수 `N`은 1 이상 20,000 이하입니다.
- 모든 코드는 길이가 같은 영문 소문자 문자열입니다. 코드 길이 `L`은 2 이상 10 이하입니다.
- `words`에는 중복이 없습니다. `checkpoints`는 `words`의 원소를 1개 이상 담고 있으며 중복이 없습니다.
- `start`와 `target`은 모두 `words`에 속합니다. 두 값은 같을 수 있습니다.
- 시간 제한은 3초, 메모리 제한은 512MB입니다.

## 풀이 접근법

### 핵심 아이디어

한 번의 변환 비용이 모두 1이므로 BFS로 최소 횟수를 구할 수 있습니다. 같은 코드에 서 있어도 검수를 거쳤는지에 따라 목표에 도착했을 때의 결과가 달라지므로, `(현재 코드, 검수 여부)`를 하나의 방문 상태로 기록합니다. 이웃을 빠르게 찾으려면 `cold`와 `sold`가 `*old`를 공유하는 것처럼, 한 위치를 `*`로 바꾼 패턴별로 코드를 묶습니다.

### 단계별 풀이 과정

1. 각 코드에서 패턴을 `L`개 만듭니다. 예를 들어 `cold`는 `*old`, `c*ld`, `co*d`, `col*` 네 묶음에 들어갑니다. 같은 패턴에 속한 서로 다른 코드는 정확히 한 글자만 다릅니다.
2. 출발 코드가 검수용인지 확인합니다. 출발 코드와 검수 여부를 방문 처리하고 거리 `0`으로 큐에 넣습니다.
3. 큐에서 꺼낸 코드가 목표 코드이고 검수도 마쳤다면 현재 거리를 반환합니다. 그 외에는 현재 코드의 패턴 묶음에서 이웃을 찾습니다. 이미 검수를 마쳤거나 이웃이 검수용이면 다음 상태의 검수 여부는 참입니다.
4. 같은 패턴 묶음은 **현재 검수 여부별로 한 번씩만** 펼칩니다. 같은 검수 상태에서 그 묶음을 다시 펼쳐도 도달할 이웃과 다음 검수 상태가 같습니다. BFS에서는 먼저 펼친 쪽의 거리가 더 짧거나 같습니다.
5. 새 상태는 큐에 넣을 때 방문 처리합니다. 큐가 빌 때까지 답을 찾지 못하면 `-1`을 반환합니다.

## 코드 풀이

### Python

```python
from collections import defaultdict, deque


def minChanges(words, checkpoints, start, target):
    checkpoints = set(checkpoints)
    length = len(start)
    groups = defaultdict(list)

    for word in words:
        for i in range(length):
            pattern = word[:i] + "*" + word[i + 1:]
            groups[pattern].append(word)

    checked = start in checkpoints
    queue = deque([(start, checked, 0)])
    visited = {(start, checked)}
    expanded = set()

    while queue:
        word, checked, distance = queue.popleft()
        if word == target and checked:
            return distance

        for i in range(length):
            pattern = word[:i] + "*" + word[i + 1:]
            # 검수 전후에 같은 묶음을 한 번씩 사용할 수 있다.
            group_state = (pattern, checked)
            if group_state in expanded:
                continue
            expanded.add(group_state)

            for neighbor in groups[pattern]:
                if neighbor == word:
                    continue
                next_checked = checked or neighbor in checkpoints
                state = (neighbor, next_checked)
                if state in visited:
                    continue
                visited.add(state)
                queue.append((neighbor, next_checked, distance + 1))

    return -1
```

### JavaScript

```javascript
function minChanges(words, checkpoints, start, target) {
  const checkpointSet = new Set(checkpoints);
  const groups = new Map();

  function patternAt(word, i) {
    return word.slice(0, i) + "*" + word.slice(i + 1);
  }

  for (const word of words) {
    for (let i = 0; i < word.length; i++) {
      const pattern = patternAt(word, i);
      if (!groups.has(pattern)) groups.set(pattern, []);
      groups.get(pattern).push(word);
    }
  }

  // 인덱스 0은 검수 전, 1은 검수 후를 뜻한다.
  const visited = [new Set(), new Set()];
  const expanded = [new Set(), new Set()];
  const initial = checkpointSet.has(start) ? 1 : 0;
  const queue = [[start, initial, 0]];
  visited[initial].add(start);

  for (let head = 0; head < queue.length; head++) {
    const [word, checked, distance] = queue[head];
    if (word === target && checked === 1) return distance;

    for (let i = 0; i < word.length; i++) {
      const pattern = patternAt(word, i);
      if (expanded[checked].has(pattern)) continue;
      expanded[checked].add(pattern);

      for (const neighbor of groups.get(pattern)) {
        if (neighbor === word) continue;
        const nextChecked = checked === 1 || checkpointSet.has(neighbor) ? 1 : 0;
        if (visited[nextChecked].has(neighbor)) continue;
        visited[nextChecked].add(neighbor);
        queue.push([neighbor, nextChecked, distance + 1]);
      }
    }
  }

  return -1;
}
```

## 시간·공간 복잡도

- **시간 복잡도**: 평균 `O(N × L²)` — 코드마다 길이 `L`인 패턴을 `L`개 만듭니다. BFS는 코드당 최대 두 상태를 처리하고, 각 묶음의 원소 목록은 최대 두 번 훑습니다.
- **공간 복잡도**: `O(N × L²)` — 최대 `N × L`개의 서로 다른 패턴 문자열을 저장하며, 각 문자열의 길이는 `L`입니다.

## 틀리기 쉬운 포인트

- **코드만으로 방문 처리하면 필요한 왕복을 놓칩니다.** 첫 번째 예시에서 `(cold, 검수 전)`과 `(cold, 검수 후)`는 서로 다른 상태입니다.
- **패턴 묶음을 처음 사용한 즉시 삭제하면 안 됩니다.** `cold → sold`에서 사용한 `*old`는 검수 후 `sold → cold`로 돌아갈 때도 필요합니다.
- **출발과 목표가 같아도 정답이 항상 `0`인 것은 아닙니다.** 출발 코드가 검수용이면 `0`입니다. 그 외에는 검수용 코드를 거쳐 출발점으로 돌아와야 합니다.

## 유사 문제 패턴

- **충전소를 거치는 최소 정거장 수** — `(정거장, 충전소 방문 여부)`를 상태로 두면 필수 경유 조건을 만족하는 최단 경로를 구할 수 있습니다.
- **벽을 한 번 부술 수 있는 격자 탐색** — `(위치, 벽을 부쉈는지 여부)`를 기록합니다. 같은 칸에서도 벽을 부술 기회가 남았는지에 따라 다음 이동이 달라집니다.