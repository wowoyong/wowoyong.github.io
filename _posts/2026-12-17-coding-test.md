---
title: "[코딩 테스트] 2026-12-17 — 슬라이딩 윈도우 최댓값"
date: 2026-12-17 09:30:00 +0900
categories: [코딩 테스트]
tags: [coding-test, array]
---
## 오늘의 문제 선정 이유

> 물류 최적화 도구 Nextmv에서 착안해, 배송 기록에서 연속된 `k`일마다 필요한 최대 예비 차량 수를 `Deque`로 구합니다.

## 문제 설명

물류센터는 매일 배송에 필요한 차량 수와 이미 배정된 차량 수를 기록합니다. 필요한 차량이 8대이고 배정된 차량이 5대라면, 그날은 예비 차량 3대가 필요합니다.

센터는 연속된 `k`일 동안 같은 예비 차량을 빌리려고 합니다. 예비 차량은 매일 운행을 마치면 센터로 돌아와 다음 날 다시 쓸 수 있습니다. 따라서 첫날에 3대, 다음 날에 2대가 부족하다면, 이틀 동안 빌릴 차량은 3대면 충분합니다.

`records[i]`는 `[필요한 차량 수, 배정된 차량 수]`입니다. 가능한 모든 시작일에 대해, 그날부터 `k`일 동안 빌려야 하는 **최소 예비 차량 수**를 시작일 순서대로 반환하는 함수 `solution(records, k)`를 작성하세요.

## 입출력 예시

```
입력: records = [[8, 5], [6, 5], [9, 7], [5, 5], [11, 7]], k = 3
출력: [3, 2, 4]
설명: 날짜별 부족분은 [3, 1, 2, 0, 4]입니다. 첫 3일에는 3대가 필요합니다.
      시작일을 하루 옮기면 1일 차가 빠지므로 2대면 충분합니다.
      마지막 구간에는 5일 차의 부족분을 채울 4대가 필요합니다.
```

```
입력: records = [[4, 7], [6, 6], [8, 6], [9, 7], [5, 5]], k = 2
출력: [0, 2, 2, 2]
설명: 날짜별 부족분은 [0, 0, 2, 2, 0]입니다. 첫 이틀에는 예비 차량이 필요 없습니다.
      3일 차와 4일 차에 부족한 차량은 같은 예비 차량 2대로 충당할 수 있습니다.
```

## 제약 조건

- 기록 수 `n`은 `1 ≤ n ≤ 200,000`입니다.
- 대여 기간 `k`는 `1 ≤ k ≤ n`인 정수입니다.
- 필요한 차량 수와 배정된 차량 수는 각각 `0` 이상 `10⁹` 이하인 정수입니다.
- 반환할 배열의 길이는 `n - k + 1`입니다.
- 시간 제한은 2초입니다.

## 풀이 접근법

### 핵심 아이디어

각 구간에서 빌릴 차량 수는 그 구간의 일별 부족분 중 최댓값입니다. 새 날짜의 부족분이 이전 날짜보다 크거나 같으면, 새 날짜가 구간에 더 오래 남으므로 이전 날짜는 후보에서 지울 수 있습니다. 이 규칙으로 `Deque`에 부족분이 큰 순서대로 날짜를 보관하면 맨 앞이 항상 현재 구간의 최댓값입니다.

### 단계별 풀이 과정

1. 날짜를 인덱스 `i = 0`부터 순서대로 읽습니다. 오늘의 부족분은 `max(0, 필요한 차량 수 - 배정된 차량 수)`입니다.
2. 현재 구간의 시작 인덱스는 `i - k + 1`입니다. `Deque` 맨 앞의 인덱스가 이 값보다 작으면 구간을 벗어났으므로 제거합니다.
3. `Deque` 맨 뒤의 부족분이 오늘의 부족분보다 작거나 같은 동안 맨 뒤를 제거합니다. 그런 다음 오늘의 인덱스와 부족분을 넣습니다.
4. `i ≥ k - 1`이면 `k`일이 모두 모였습니다. 맨 앞의 부족분을 결과에 추가합니다.

## 코드 풀이

### Python

```python
from collections import deque


def solution(records, k):
    # (날짜 인덱스, 부족분)을 부족분이 큰 순서대로 보관합니다.
    candidates = deque()
    answer = []

    for day, (required, assigned) in enumerate(records):
        shortage = max(0, required - assigned)
        start = day - k + 1

        while candidates and candidates[0][0] < start:
            candidates.popleft()

        # 오늘보다 일찍 빠지고 부족분도 작거나 같은 후보를 제거합니다.
        while candidates and candidates[-1][1] <= shortage:
            candidates.pop()

        candidates.append((day, shortage))

        if day >= k - 1:
            answer.append(candidates[0][1])

    return answer
```

### JavaScript

```javascript
function solution(records, k) {
  // 길이 k인 배열을 원형으로 사용해 양쪽 끝에서 후보를 제거합니다.
  const candidates = new Array(k);
  const answer = [];
  let head = 0;
  let tail = 0;

  for (let day = 0; day < records.length; day++) {
    const [required, assigned] = records[day];
    const shortage = Math.max(0, required - assigned);
    const start = day - k + 1;

    // head는 첫 후보, tail은 마지막 후보 바로 다음 위치입니다.
    while (head < tail && candidates[head % k].day < start) {
      head++;
    }

    while (head < tail && candidates[(tail - 1) % k].shortage <= shortage) {
      tail--;
    }

    candidates[tail % k] = { day, shortage };
    tail++;

    if (day >= k - 1) {
      answer.push(candidates[head % k].shortage);
    }
  }

  return answer;
}
```

## 시간·공간 복잡도

- **시간 복잡도**: O(n) — 각 날짜는 `Deque`에 한 번 들어가고 최대 한 번 빠집니다.
- **공간 복잡도**: O(k) — 반환 배열을 제외하면 현재 구간에 속한 후보를 최대 `k`개 보관합니다.

## 틀리기 쉬운 포인트

- **구간의 첫날도 포함합니다.** 시작 인덱스가 `start`라면 `day < start`인 후보만 만료됩니다. `day == start`인 후보까지 지우면 현재 최댓값을 잃을 수 있습니다.
- **부족분이 같으면 더 최근 날짜를 남깁니다.** 두 번째 예시에서 3일 차와 4일 차의 부족분은 모두 2입니다. 마지막 구간에는 4일 차만 남으므로 새 후보의 날짜를 꼭 저장해야 합니다.
- **남는 차량은 다음 날 부족분을 줄이지 않습니다.** 매일의 부족분을 먼저 `0` 이상으로 계산하세요. 특히 `k = 1`일 때는 이 일별 부족분이 그대로 정답입니다.

## 유사 문제 패턴

- **최근 `k`회 요청의 최대 응답 시간** — 요청 번호와 응답 시간을 저장하면 새 요청이 들어올 때마다 최근 최댓값을 구할 수 있습니다.
- **연속 `k`일의 최저 재고량** — 후보를 재고량이 작은 순서대로 유지하면 같은 방식으로 구간 최솟값을 구할 수 있습니다.
- **최근 10분의 최대 센서값** — 측정 간격이 불규칙해도 적용할 수 있습니다. 측정값이 시각 순서로 들어오면 인덱스 대신 측정 시각으로 만료 여부를 판단합니다.