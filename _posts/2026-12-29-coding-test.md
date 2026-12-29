---
title: "[코딩 테스트] 2026-12-29 — 0/1 배낭 문제"
date: 2026-12-29 09:30:00 +0900
categories: [코딩 테스트]
tags: [coding-test, array, dp]
---
## 오늘의 문제 선정 이유

> 개발 학습 로드맵과 무료 프로그래밍 도서 트렌드에서 착안해, 저장 공간이 제한된 기기에 어떤 학습 자료를 담을지 결정하는 문제를 골랐습니다.

## 문제 설명

코딩 면접을 준비하는 개발자가 통학 중에 볼 자료를 내려받으려 합니다. 기기에 남은 저장 공간은 `C` MB입니다. 각 자료에는 파일 크기와 학습 점수가 있습니다.

자료는 통째로 내려받아야 하며, 각 자료는 한 번만 선택할 수 있습니다. 선택한 자료의 크기 합이 `C` 이하가 되도록 **학습 점수의 합을 최대화**하세요. 최대 점수를 얻는 방법이 여러 가지라면 **사용한 저장 공간이 가장 작은 방법**을 고르세요.

첫 줄에는 자료 수 `N`과 남은 저장 공간 `C`가 주어집니다. 다음 `N`개 줄에는 각 자료의 크기와 학습 점수가 주어집니다. 최대 점수와 그 점수를 얻는 데 필요한 최소 저장 공간을 공백으로 구분해 출력하세요. 아무 자료도 담을 수 없다면 `0 0`을 출력하세요.

## 입출력 예시

```
입력:
4 10
6 10
5 9
4 8
3 7

출력: 18 10
설명: 첫 번째 자료와 세 번째 자료를 선택하면 10 MB로 최대 점수 18을 얻습니다.
```

```
입력:
3 8
8 14
3 6
4 8

출력: 14 7
설명: 첫 번째 자료만 담아도 14점입니다. 두 번째와 세 번째 자료를 함께 담으면 같은 점수를 7 MB로 얻습니다.
```

```
입력:
2 3
4 10
5 20

출력: 0 0
설명: 두 자료 모두 남은 저장 공간보다 큽니다.
```

## 제약 조건

- 자료 수 `N`은 1 이상 100 이하입니다.
- 저장 공간 `C`는 1 이상 10,000 이하의 정수입니다.
- 각 자료의 크기는 1 이상 10,000 이하의 정수입니다.
- 각 자료의 학습 점수는 1 이상 100,000 이하의 정수입니다.
- 시간 제한은 2초이며, 메모리 제한은 256 MB입니다.

## 풀이 접근법

### 핵심 아이디어

자료가 `N`개면 선택 조합은 `2^N`개지만, 사용한 용량은 `0`부터 `C`까지입니다. 같은 자료들까지 검토했고 사용한 용량도 같다면, 이후에 담을 수 있는 자료가 같으므로 점수가 가장 높은 조합 하나만 남기면 됩니다. 따라서 `dp[used]`에 정확히 `used` MB를 사용해 얻을 수 있는 최대 점수를 저장합니다.

### 단계별 풀이 과정

1. `dp[0]`을 `0`으로 둡니다. 아직 양수 용량을 정확히 채울 방법은 없으므로 나머지 칸을 `-1`로 채웁니다.
2. 크기가 `size`이고 점수가 `score`인 자료를 하나 읽습니다. 이 자료를 담아 정확히 `used` MB를 쓰려면, 앞서 고른 자료들이 정확히 `used - size` MB를 차지해야 합니다.
3. `used`를 `C`부터 `size`까지 **내림차순**으로 확인합니다. `dp[used - size]`가 `-1`이면 건너뜁니다. 그 외에는 기존 점수 `dp[used]`와 새 자료를 담은 점수 `dp[used - size] + score` 중 큰 값을 저장합니다. 작은 용량의 칸은 이번 자료로 갱신되기 전이므로 같은 자료를 두 번 담지 않습니다.
4. 모든 자료를 처리한 뒤 `dp`를 용량이 작은 순서로 읽습니다. 지금까지의 최고 점수보다 **클 때만** 점수와 용량을 함께 갱신합니다. 그러면 동점일 때 먼저 찾은 작은 용량이 남습니다.

## 코드 풀이

### Python

```python
import sys


def solve():
    read = sys.stdin.buffer.readline
    n, capacity = map(int, read().split())

    # 인덱스는 정확히 사용한 용량이며, -1은 도달할 수 없다는 뜻이다.
    dp = [-1] * (capacity + 1)
    dp[0] = 0

    for _ in range(n):
        size, score = map(int, read().split())

        # 작은 용량의 칸을 읽을 때는 아직 이번 자료가 반영되지 않았다.
        for used in range(capacity, size - 1, -1):
            previous = dp[used - size]
            if previous != -1:
                dp[used] = max(dp[used], previous + score)

    best_score = 0
    best_size = 0
    for used, score in enumerate(dp):
        if score > best_score:
            best_score = score
            best_size = used

    print(best_score, best_size)


if __name__ == "__main__":
    solve()
```

### JavaScript

```javascript
const fs = require("fs");

function solve(input) {
  const values = input.trim().split(/\s+/).map(Number);
  const [n, capacity] = values;

  // 인덱스는 정확히 사용한 용량이며, -1은 도달할 수 없다는 뜻이다.
  const dp = new Int32Array(capacity + 1).fill(-1);
  dp[0] = 0;

  for (let i = 0; i < n; i++) {
    const size = values[2 + 2 * i];
    const score = values[3 + 2 * i];

    // 이번 자료를 한 번만 반영하도록 큰 용량부터 갱신한다.
    for (let used = capacity; used >= size; used--) {
      const previous = dp[used - size];
      if (previous !== -1) {
        dp[used] = Math.max(dp[used], previous + score);
      }
    }
  }

  let bestScore = 0;
  let bestSize = 0;
  for (let used = 1; used <= capacity; used++) {
    if (dp[used] > bestScore) {
      bestScore = dp[used];
      bestSize = used;
    }
  }

  return `${bestScore} ${bestSize}`;
}

console.log(solve(fs.readFileSync(0, "utf8")));
```

## 시간·공간 복잡도

- **시간 복잡도**: `O(N × C)` — 자료마다 최대 `C`개의 용량을 확인합니다.
- **공간 복잡도**: Python은 `O(C)`, JavaScript는 `O(N + C)` — 두 코드 모두 `C + 1`칸의 점수표를 쓰며, JavaScript 코드는 입력 전체도 배열에 저장합니다.

## 틀리기 쉬운 포인트

- 용량을 오름차순으로 갱신하면 자료 하나를 여러 번 담을 수 있습니다. 예를 들어 3 MB에 5점인 자료 하나로 `dp[3]`을 갱신한 직후 그 값을 읽어 `dp[6]`까지 10점으로 만들게 됩니다.
- 도달할 수 없는 칸에 점수를 더하면 잘못된 조합이 생깁니다. `-1`에 양수 점수를 더하기 전에 이전 칸에 도달할 수 있는지 확인하세요.
- `dp[C]`는 정확히 `C` MB를 쓴 경우만 나타냅니다. 두 번째 예시처럼 더 작은 용량에서도 최고 점수가 나올 수 있으므로 전체 표에서 답을 찾으세요.

## 유사 문제 패턴

- **회귀 테스트 선택** — 각 테스트의 실행 시간과 중요도가 주어질 때, 제한 시간 안에 한 번씩 실행할 테스트를 골라 중요도 합을 최대화합니다.
- **오프라인 지도 선택** — 지역별 지도 파일의 크기와 예상 방문 횟수가 주어질 때, 저장 공간 안에서 예상 방문 횟수의 합이 가장 큰 지역 조합을 구합니다.