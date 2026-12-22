---
title: "[코딩 테스트] 2026-12-22 — Three Sum"
date: 2026-12-22 09:30:00 +0900
categories: [코딩 테스트]
tags: [coding-test, sort]
---
## 오늘의 문제 선정 이유
> 오늘 Hacker News에 오른 물류 알고리즘에서 착안해, 세 배송 요청의 적재량 변화가 서로 상쇄되는 조합을 `Three Sum`으로 찾아봅니다.

## 문제 설명

물류 센터가 배송 요청을 세 건씩 묶어 처리하려고 합니다. 배열 `changes`의 각 원소는 요청 한 건을 처리했을 때의 적재량 변화입니다. 양수는 상차, 음수는 하차, `0`은 적재량에 변화가 없는 요청을 뜻합니다.

서로 다른 요청 세 건을 골라 변화량의 합이 `0`이 되는 **모든 값 조합**을 찾으세요. 각 조합을 실제 요청으로 몇 가지 방법으로 만들 수 있는지도 구하세요.

결과는 `[a, b, c, 방법 수]` 형태의 배열로 반환합니다. 각 조합은 `a ≤ b ≤ c`를 만족해야 합니다. 결과는 `a`, `b`, `c` 순으로 오름차순 정렬하세요. 가능한 조합이 없으면 빈 배열을 반환하세요.

변화량이 같아도 배열의 위치가 다르면 서로 다른 요청입니다. 단, 같은 요청 세 건을 고르는 순서는 방법 수에 영향을 주지 않습니다.

## 입출력 예시

```
입력: changes = [-2, 1, 0, 2, 1, -2]
출력: [[-2, 0, 2, 2], [-2, 1, 1, 2]]
설명: [-2, 0, 2]에서는 -2를 두 건 중 하나 고를 수 있습니다.
      [-2, 1, 1]에서는 1인 요청 두 건을 모두 써야 합니다. -2만 고를 수 있어 두 가지입니다.
```

```
입력: changes = [0, 0, 0, 0]
출력: [[0, 0, 0, 4]]
설명: 네 건 중 제외할 한 건을 고르면 나머지 세 건이 정해집니다.
```

```
입력: changes = [-4, 2, 5]
출력: []
설명: -4와 짝을 이루려면 2가 두 건 필요하지만, 실제 요청은 한 건뿐입니다.
```

## 제약 조건

- `3 ≤ changes.length ≤ 1,000`
- `-1,000,000 ≤ changes[i] ≤ 1,000,000`
- 모든 변화량은 정수입니다.
- 시간 제한은 2초입니다.

## 풀이 접근법

### 핵심 아이디어

요청 세 건을 직접 고르면 같은 값 조합을 여러 번 검사하므로, 먼저 값별 요청 수를 셉니다. 서로 다른 값을 정렬한 뒤 가장 작은 값 `a`를 고정하면, 나머지 두 값은 합이 `-a`가 되도록 두 포인터로 찾을 수 있습니다. 조합을 찾은 뒤에는 각 값의 요청 수만으로 방법 수를 계산할 수 있습니다.

### 단계별 풀이 과정

1. 각 값의 등장 횟수를 세고, 서로 다른 값만 모아 오름차순으로 정렬합니다.
2. 첫 번째 값 `a`를 작은 값부터 하나씩 고정합니다. 왼쪽 포인터는 **`a`의 위치**에, 오른쪽 포인터는 마지막 위치에 둡니다. 왼쪽을 `a`의 위치에서 시작해야 `a`를 두 번 쓰는 조합도 찾을 수 있습니다.
3. 두 포인터가 가리키는 값을 `b`, `c`라고 합니다. `a + b + c < 0`이면 현재 `b`에 가장 큰 후보 `c`를 더해도 부족하므로 왼쪽 포인터를 한 칸 옮깁니다. 반대로 합이 `0`보다 크면 오른쪽 포인터를 한 칸 줄입니다.
4. 합이 `0`이면 아래 표로 방법 수를 구합니다. `A`, `B`, `C`는 각각 `a`, `b`, `c`의 등장 횟수입니다. 같은 값의 요청 `k`건에서 두 건을 고르는 방법은 `k × (k - 1) / 2`가지입니다.

   | 값의 관계 | 방법 수 |
   |---|---|
   | `a < b < c` | `A × B × C` |
   | `a = b < c` | `A × (A - 1) / 2 × C` |
   | `a < b = c` | `A × B × (B - 1) / 2` |
   | `a = b = c` | `A × (A - 1) × (A - 2) / 6` |

5. 방법 수가 양수일 때만 결과에 추가합니다. 합이 `0`인 순간에는 현재 `b`와 짝이 되는 `c`가 하나로 정해지므로 두 포인터를 모두 안쪽으로 옮깁니다. 왼쪽 포인터가 오른쪽을 넘어갈 때까지 반복합니다.

## 코드 풀이

### Python

```python
from collections import Counter


def solution(changes):
    counts = Counter(changes)
    values = sorted(counts)
    result = []

    for i, a in enumerate(values):
        # 같은 값을 여러 번 쓰는 후보도 검사한다.
        left = i
        right = len(values) - 1

        while left <= right:
            b, c = values[left], values[right]
            total = a + b + c

            if total < 0:
                left += 1
            elif total > 0:
                right -= 1
            else:
                x, y, z = counts[a], counts[b], counts[c]

                # 정렬된 세 값의 양 끝이 같으면 모두 같은 값이다.
                if a == c:
                    ways = x * (x - 1) * (x - 2) // 6
                elif a == b:
                    ways = x * (x - 1) // 2 * z
                elif b == c:
                    ways = x * (y * (y - 1) // 2)
                else:
                    ways = x * y * z

                if ways > 0:
                    result.append([a, b, c, ways])

                left += 1
                right -= 1

    return result
```

### JavaScript

```javascript
function solution(changes) {
  const counts = new Map();
  for (const value of changes) {
    counts.set(value, (counts.get(value) ?? 0) + 1);
  }

  const values = [...counts.keys()].sort((a, b) => a - b);
  const result = [];

  for (let i = 0; i < values.length; i++) {
    const a = values[i];
    // 같은 값을 여러 번 쓰는 후보도 검사한다.
    let left = i;
    let right = values.length - 1;

    while (left <= right) {
      const b = values[left];
      const c = values[right];
      const total = a + b + c;

      if (total < 0) {
        left++;
      } else if (total > 0) {
        right--;
      } else {
        const x = counts.get(a);
        const y = counts.get(b);
        const z = counts.get(c);
        let ways;

        // 정렬된 세 값의 양 끝이 같으면 모두 같은 값이다.
        if (a === c) {
          ways = (x * (x - 1) * (x - 2)) / 6;
        } else if (a === b) {
          ways = ((x * (x - 1)) / 2) * z;
        } else if (b === c) {
          ways = x * ((y * (y - 1)) / 2);
        } else {
          ways = x * y * z;
        }

        if (ways > 0) {
          result.push([a, b, c, ways]);
        }

        left++;
        right--;
      }
    }
  }

  return result;
}
```

## 시간·공간 복잡도

`n`은 요청 수, `m`은 서로 다른 값의 수, `r`은 결과에 담긴 조합 수입니다.

- **시간 복잡도**: 평균 `O(n + m²)` — 빈도 집계에 평균 `O(n)`, 정렬에 `O(m log m)`, 첫 값 `m`개에 대한 두 포인터 탐색에 `O(m²)`가 걸립니다.
- **공간 복잡도**: `O(m + r)` — 빈도표와 정렬된 값 배열에 `O(m)`, 결과에 `O(r)` 공간을 씁니다.

## 틀리기 쉬운 포인트

- 반복 조건은 `left <= right`입니다. `left < right`로 쓰면 두 포인터가 같은 값을 가리켜야 하는 `[-2, 1, 1]`을 놓칩니다.
- 합이 `0`이어도 요청 수가 부족할 수 있습니다. `[-4, 2, 5]`에서 값만 보면 `[-4, 2, 2]`가 후보지만, 방법 수를 계산하면 `0`입니다.
- 세 값이 모두 같은 경우를 먼저 처리하세요. `[0, 0, 0]`에 두 값만 같을 때의 공식을 적용하면 이미 고른 요청을 다시 세게 됩니다.

## 유사 문제 패턴

- **목표 합을 만드는 세 금액** — 목표 금액이 `T`라면 첫 금액 `a`를 고정하고, 두 포인터로 합이 `T - a`인 나머지 두 금액을 찾습니다.
- **목표에 가장 가까운 세 수의 합** — 세 수의 합과 목표의 차이를 매번 기록합니다. 합이 목표보다 작으면 왼쪽 포인터를, 크면 오른쪽 포인터를 움직입니다.
- **네 수의 합** — 정렬한 배열에서 앞의 두 수를 고정합니다. 남은 구간에서 필요한 합을 만드는 두 수를 같은 방식으로 찾습니다.