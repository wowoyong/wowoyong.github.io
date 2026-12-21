---
title: "[코딩 테스트] 2026-12-21 — 0/1 배낭 문제"
date: 2026-12-21 09:30:00 +0900
categories: [코딩 테스트]
tags: [coding-test, array, dp]
---
## 오늘의 문제 선정 이유

> 공개 API 목록과 셀프 호스팅 서비스에 대한 관심을 바탕으로, 제한된 캐시 공간에 어떤 데이터를 담을지 결정하는 문제를 골랐습니다.

## 문제 설명

여러 공개 API를 사용하는 대시보드가 있습니다. 하루를 시작할 때 일부 API의 응답을 캐시에 저장하면, 그날 해당 API로 보낼 외부 호출을 줄일 수 있습니다.

배열 `snapshots`의 각 원소는 `[size, saved]`입니다. `size`는 응답 전체를 저장하는 데 필요한 공간이고, `saved`는 저장했을 때 하루 동안 줄일 수 있는 호출 수입니다. 각 원소는 서로 다른 API를 나타냅니다. 응답은 통째로 한 번만 저장할 수 있으며, 여러 응답을 저장하면 각각의 절감 호출 수가 더해집니다.

캐시 용량 `capacity`가 주어질 때, **줄일 수 있는 호출 수를 최대화**하세요. 같은 호출 수를 줄일 수 있다면 **공간을 가장 적게 쓰는 조합**을 선택하세요.

`[최대 절감 호출 수, 사용한 공간]`을 반환하세요. 어떤 응답도 담을 수 없다면 `[0, 0]`을 반환하세요.

## 입출력 예시

```
입력: capacity = 7, snapshots = [[2, 8], [3, 9], [5, 17], [4, 13]]
출력: [25, 7]
설명: 첫 번째와 세 번째 응답을 저장하면 공간 7을 쓰고 호출 25회를 줄입니다.
```

```
입력: capacity = 5, snapshots = [[2, 7], [3, 9], [4, 16]]
출력: [16, 4]
설명: 첫 번째와 두 번째 응답을 함께 담아도, 세 번째 응답만 담아도 16회를 줄입니다. 세 번째 응답만 담으면 공간을 1만큼 아낍니다.
```

```
입력: capacity = 2, snapshots = [[3, 12], [4, 20]]
출력: [0, 0]
설명: 두 응답 모두 캐시 용량보다 큽니다.
```

## 제약 조건

- 응답 수 `n`은 1 이상 200 이하입니다.
- `capacity`는 0 이상 10,000 이하인 정수입니다.
- `size`는 1 이상 10,000 이하인 정수입니다.
- `saved`는 1 이상 1,000,000 이하인 정수입니다.
- 시간 제한은 2초입니다.

## 풀이 접근법

### 핵심 아이디어

지금까지 같은 공간을 사용한 두 조합은 남은 응답을 담을 여유도 같습니다. 따라서 절감 호출 수가 더 큰 조합만 남겨도 됩니다. 0/1 배낭 DP를 사용해 `dp[used]`에 공간을 **정확히 `used`만큼** 썼을 때의 최대 절감 호출 수를 기록하면, 동점일 때 사용한 공간도 비교할 수 있습니다.

### 단계별 풀이 과정

1. `dp`를 `capacity + 1`칸 만들고 모두 `-1`로 채웁니다. `-1`은 아직 만들 수 없는 공간입니다. 아무것도 담지 않은 상태인 `dp[0]`만 `0`으로 둡니다.
2. 응답 `[size, saved]`를 하나씩 처리합니다. `used`를 `capacity`부터 `size`까지 내림차순으로 순회합니다. `dp[used - size]`가 `-1`이 아니면, 기존 `dp[used]`와 `dp[used - size] + saved` 중 큰 값을 남깁니다. 작은 칸을 나중에 갱신하므로, 값을 읽는 시점의 `dp[used - size]`에는 현재 응답이 들어 있지 않습니다.
3. 모든 응답을 처리한 뒤 `dp`를 작은 인덱스부터 확인합니다. 절감 호출 수가 이전 최댓값보다 클 때만 답을 바꾸면, 동점일 때는 먼저 찾은 작은 공간이 남습니다.

## 코드 풀이

### Python

```python
def solution(capacity, snapshots):
    # dp[used]는 공간을 정확히 used만큼 썼을 때의 최대 절감 호출 수다.
    dp = [-1] * (capacity + 1)
    dp[0] = 0

    for size, saved in snapshots:
        # 현재 응답을 두 번 담지 않도록 큰 공간부터 갱신한다.
        for used in range(capacity, size - 1, -1):
            previous = dp[used - size]
            if previous != -1:
                dp[used] = max(dp[used], previous + saved)

    best_used = 0
    for used in range(1, capacity + 1):
        if dp[used] > dp[best_used]:
            best_used = used

    return [dp[best_used], best_used]
```

### JavaScript

```javascript
function solution(capacity, snapshots) {
  // 도달할 수 없는 공간은 -1로 표시한다.
  const dp = Array(capacity + 1).fill(-1);
  dp[0] = 0;

  for (const [size, saved] of snapshots) {
    // 현재 응답을 두 번 담지 않도록 큰 공간부터 갱신한다.
    for (let used = capacity; used >= size; used--) {
      const previous = dp[used - size];
      if (previous !== -1) {
        dp[used] = Math.max(dp[used], previous + saved);
      }
    }
  }

  let bestUsed = 0;
  for (let used = 1; used <= capacity; used++) {
    if (dp[used] > dp[bestUsed]) {
      bestUsed = used;
    }
  }

  return [dp[bestUsed], bestUsed];
}
```

## 시간·공간 복잡도

- **시간 복잡도**: O(n × (capacity + 1)) — 응답마다 최대 `capacity + 1`개의 상태를 확인합니다.
- **공간 복잡도**: O(capacity + 1) — 모든 응답이 하나의 DP 배열을 공유합니다.

## 틀리기 쉬운 포인트

- **순회 방향** — 공간을 오름차순으로 갱신하면 같은 응답을 여러 번 담을 수 있습니다. 예를 들어 `[2, 7]` 하나를 처리하면서 방금 만든 `dp[2] = 7`을 다시 읽으면 `dp[4] = 14`가 됩니다.
- **도달할 수 없는 상태** — `previous`가 `-1`인 상태에서 `saved`를 더하면 불가능한 조합이 유효한 점수처럼 기록됩니다. 덧셈 전에 도달 여부를 확인하세요.
- **동점 처리** — 마지막 순회에서 `>=`를 쓰면 같은 점수를 낸 더 큰 공간이 답을 덮어씁니다. 작은 공간부터 확인할 때는 `>`를 사용하세요.

## 유사 문제 패턴

- **오프라인 지도 선택** — 저장 용량 안에서 지도 구역을 골라 오프라인으로 조회할 수 있는 장소 수를 최대화합니다. 각 장소는 한 구역에만 속합니다.
- **배치 작업 선택** — 하나의 서버에서 정해진 시간 동안 실행할 작업을 고릅니다. 각 작업을 최대 한 번 실행할 때 완료 보상의 합을 최대화합니다.