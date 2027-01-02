---
title: "[코딩 테스트] 2027-01-02 — 최장 증가 부분 수열 (LIS)"
date: 2027-01-02 09:30:00 +0900
categories: [코딩 테스트]
tags: [coding-test, dp]
---
## 오늘의 문제 선정 이유

> 오늘 소개된 물류 최적화 서비스 Nextmv에서 아이디어를 얻어, 필수 배송지를 포함할 때 최장 증가 부분 수열의 길이를 구하는 문제를 만들었습니다.

## 문제 설명

물류 센터가 직선 도로를 따라 배송할 주문 `n`개를 접수했습니다. 배열 `positions`에는 각 주문의 배송지 좌표가 **접수 순서대로** 들어 있습니다.

기사 한 명이 주문 일부를 골라 배송합니다. 선택한 주문은 접수 순서대로 처리해야 하며, 다음 배송지의 좌표는 직전 배송지의 좌표보다 **엄격히 커야** 합니다. 같은 좌표의 주문 두 개를 연달아 처리할 수 없습니다.

오늘은 접수 순서가 `k`번째인 주문을 반드시 배송해야 합니다. 이 주문을 포함해 처리할 수 있는 최대 주문 수를 구하세요.

첫째 줄에 `n`과 `k`가 주어집니다. 둘째 줄에 배송지 좌표 `n`개가 주어집니다. `k`는 1부터 시작합니다. 최대 주문 수를 정수 하나로 출력하세요.

## 입출력 예시

```
입력:
8 5
2 4 6 8 3 7 5 9

출력: 4
설명: 필수 배송지의 좌표는 3입니다. 좌표 2, 3, 5, 9를 차례로 방문할 수 있습니다.
```

```
입력:
6 3
1 4 4 4 5 5

출력: 3
설명: 좌표 1, 세 번째 주문의 좌표 4, 좌표 5를 선택합니다. 좌표 4와 5는 각각 한 번만 선택할 수 있습니다.
```

```
입력:
4 1
9 2 5 8

출력: 1
설명: 첫 주문이 필수입니다. 이후에 9보다 큰 좌표가 없어 첫 주문만 처리합니다.
```

## 제약 조건

- `1 ≤ n ≤ 200,000`
- `1 ≤ k ≤ n`
- `1 ≤ positions[i] ≤ 1,000,000,000`
- 같은 좌표가 여러 번 나올 수 있습니다.
- 시간 제한은 2초입니다.

## 풀이 접근법

### 핵심 아이디어

필수 배송지 앞에서는 그보다 작은 좌표만, 뒤에서는 그보다 큰 좌표만 고를 수 있으므로 양쪽의 LIS를 독립적으로 구해 이어 붙일 수 있습니다. 각 좌표에서 끝나는 LIS의 길이를 구하는 `O(n²)` DP는 앞선 좌표를 하나씩 비교하므로 `n`이 20만이면 시간이 부족합니다. 대신 길이별로 가장 작은 끝 좌표만 기록하면, 새 좌표가 들어갈 자리를 이진 탐색으로 찾을 수 있습니다.

### 단계별 풀이 과정

1. 필수 주문의 배열 인덱스를 `pivot = k - 1`로 둡니다. 필수 좌표를 `base = positions[pivot]`에 저장합니다.
2. `pivot` 앞을 접수 순서대로 읽으며 `base`보다 작은 좌표만 처리합니다. 배열 `tails`에서 `tails[i]`는 지금까지 찾은 길이 `i + 1`인 증가 부분 수열의 끝 좌표 중 최솟값입니다.
3. 좌표 `x`를 읽으면 `tails`에서 `x` 이상인 첫 번째 값을 찾아 `x`로 교체합니다. 예를 들어 `tails = [2, 7]`에서 `5`를 읽으면 `[2, 5]`가 됩니다. 길이 2를 유지하면서 다음 좌표 `6`을 이어 붙일 수 있게 됩니다. `x` 이상인 값이 없으면 가장 긴 수열 뒤에 `x`를 붙일 수 있으므로 배열 끝에 추가합니다.
4. 왼쪽 처리가 끝나면 `tails`의 길이를 저장하고 빈 `tails`로 다시 시작합니다. 이번에는 `pivot` 뒤를 접수 순서대로 읽으며 `base`보다 큰 좌표만 같은 방식으로 처리합니다.
5. `왼쪽 LIS 길이 + 1 + 오른쪽 LIS 길이`를 출력합니다. 왼쪽에서 고른 마지막 좌표는 항상 `base`보다 작고, 오른쪽에서 고른 첫 좌표는 항상 `base`보다 큽니다. 따라서 양쪽에서 구한 최대 길이를 동시에 달성할 수 있습니다.

## 코드 풀이

### Python

```python
import sys
from bisect import bisect_left


def update_tails(tails, value):
    # value 이상인 첫 위치를 찾아 같은 좌표가 길이를 늘리지 않게 한다.
    index = bisect_left(tails, value)
    if index == len(tails):
        tails.append(value)
    else:
        tails[index] = value


def main():
    read = sys.stdin.buffer.readline
    n, k = map(int, read().split())
    positions = list(map(int, read().split()))

    pivot = k - 1
    base = positions[pivot]
    left = []
    right = []

    # 양쪽 모두 원래 접수 순서대로 처리한다.
    for i in range(pivot):
        if positions[i] < base:
            update_tails(left, positions[i])

    for i in range(pivot + 1, n):
        if positions[i] > base:
            update_tails(right, positions[i])

    print(len(left) + 1 + len(right))


if __name__ == "__main__":
    main()
```

### JavaScript

```javascript
const fs = require("fs");
const input = fs.readFileSync(0, "utf8").trim().split(/\s+/).map(Number);
const [n, k] = input;
const positions = input.slice(2);

function updateTails(tails, value) {
  let low = 0;
  let high = tails.length;

  // value 이상인 첫 위치를 찾는다.
  while (low < high) {
    const mid = Math.floor((low + high) / 2);
    if (tails[mid] < value) {
      low = mid + 1;
    } else {
      high = mid;
    }
  }

  // low가 배열 길이와 같으면 새 원소가 끝에 추가된다.
  tails[low] = value;
}

const pivot = k - 1;
const base = positions[pivot];
const left = [];
const right = [];

for (let i = 0; i < pivot; i++) {
  if (positions[i] < base) {
    updateTails(left, positions[i]);
  }
}

for (let i = pivot + 1; i < n; i++) {
  if (positions[i] > base) {
    updateTails(right, positions[i]);
  }
}

console.log(left.length + 1 + right.length);
```

## 시간·공간 복잡도

- **시간 복잡도**: `O(n log n)` — 각 주문을 한 번 확인하고, 조건을 만족하는 좌표마다 이진 탐색을 한 번 수행합니다.
- **공간 복잡도**: `O(n)` — 양쪽 `tails` 배열에 저장하는 좌표 수의 합은 최대 `n - 1`입니다.

## 틀리기 쉬운 포인트

- **전체 배열의 LIS를 그대로 반환하면 필수 주문을 건너뛸 수 있습니다.** 첫 번째 예시에서 `2, 4, 6, 8, 9`의 길이는 5이지만 필수 좌표 `3`이 빠집니다.
- **이진 탐색은 `x` 이상인 첫 위치를 찾아야 합니다.** `x`보다 큰 첫 위치를 찾으면 `[5, 5]`의 두 번째 `5`가 뒤에 추가되어 길이를 2로 잘못 계산합니다.
- **필수 주문은 정확히 한 번 셉니다.** 양쪽 탐색에서 `pivot`을 제외하고 마지막에 1을 더하세요. 양쪽이 모두 비어도 정답은 1입니다.

## 유사 문제 패턴

- **작업 기록 복원** — 수집 순서를 유지하면서 버전 번호가 엄격히 증가하는 기록을 최대한 많이 남깁니다. 버전 번호 배열의 LIS 길이를 구하면 됩니다.
- **최소 주문 취소** — 남은 주문의 배송 좌표가 엄격히 증가하도록 최소 개수의 주문을 취소합니다. 전체 주문 수에서 유지할 수 있는 LIS 길이를 빼면 됩니다.