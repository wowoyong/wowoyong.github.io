---
title: "[코딩 테스트] 2026-12-16 — 중복 없는 최장 부분 문자열"
date: 2026-12-16 09:30:00 +0900
categories: [코딩 테스트]
tags: [coding-test, hash, sliding-window]
---
## 오늘의 문제 선정 이유

> 물류 경로를 다루는 Nextmv에서 착안해, 배송 기록에서 같은 거점을 두 번 방문하지 않은 최장 구간을 찾는 문제를 골랐습니다.

## 문제 설명

배송 차량의 운행 기록이 문자열 `log`로 주어집니다. 영문 대문자 하나는 물류 거점 한 곳을 뜻합니다. `|`는 한 번의 운행이 끝났다는 표시입니다.

한 번의 운행에서 **같은 거점이 두 번 나오지 않는 가장 긴 연속 구간의 길이**를 반환하세요. 구간은 운행 중간에서 시작하거나 끝날 수 있습니다. 중간에 방문한 거점을 건너뛰거나 `|`를 넘어갈 수는 없습니다. 방문한 거점이 없으면 `0`을 반환하세요.

## 입출력 예시

```
입력: log = "ABBA|CDECFA"
출력: 5
설명: 두 번째 운행의 "DECFA"는 서로 다른 거점 5곳을 연속으로 방문한 구간입니다.
```

```
입력: log = "ABBA||CD"
출력: 2
설명: 첫 번째 운행의 "AB", "BA"와 마지막 운행의 "CD"는 모두 길이가 2입니다. "BACD"는 운행 경계를 넘으므로 선택할 수 없습니다.
```

```
입력: log = "||"
출력: 0
설명: 운행 종료 표시만 있고 방문한 거점은 없습니다.
```

## 제약 조건

- `0 ≤ log의 길이 ≤ 200,000`
- `log`는 영문 대문자 `A`부터 `Z`와 운행 종료 표시 `|`로만 구성됩니다.
- `|`는 처음이나 끝에 올 수 있고, 여러 번 연속해서 나올 수도 있습니다.
- 시간 제한은 2초입니다.

## 풀이 접근법

### 핵심 아이디어

중복이 생겨도 이전에 같은 거점을 방문한 위치만 지나면 그 뒤의 구간은 그대로 쓸 수 있습니다. 따라서 `sliding window`의 오른쪽 끝을 한 칸씩 늘리고, 각 거점의 마지막 위치를 `hash map`에 저장합니다. 같은 거점이 현재 구간 안에 있을 때만 왼쪽 끝을 옮깁니다.

### 단계별 풀이 과정

1. 구간의 시작 위치 `left`와 최장 길이 `best`를 `0`으로 둡니다. 각 거점의 마지막 방문 위치를 저장할 `last_seen`을 준비합니다.
2. `right`를 한 칸씩 옮깁니다. `|`를 만나면 `left`를 `right + 1`로 옮기고 다음 문자로 넘어갑니다.
3. 거점을 만나면 마지막 방문 위치 `previous`를 확인합니다. `previous >= left`이면 현재 구간 안에서 중복된 것이므로 `left`를 `previous + 1`로 옮깁니다.
4. 현재 거점의 마지막 위치를 `right`로 갱신합니다. 이제 `left`부터 `right`까지가 **현재 위치에서 끝나는 가장 긴 유효 구간**입니다. 길이 `right - left + 1`로 `best`를 갱신합니다.
5. 기록을 끝까지 읽으면 `best`를 반환합니다.

## 코드 풀이

### Python

```python
def longest_route(log: str) -> int:
    last_seen = {}
    left = 0
    best = 0

    for right, hub in enumerate(log):
        if hub == "|":
            left = right + 1
            continue

        # 현재 구간 안에서 다시 방문한 거점만 처리한다.
        previous = last_seen.get(hub, -1)
        if previous >= left:
            left = previous + 1

        last_seen[hub] = right
        best = max(best, right - left + 1)

    return best
```

### JavaScript

```javascript
function longestRoute(log) {
  const lastSeen = new Map();
  let left = 0;
  let best = 0;

  for (let right = 0; right < log.length; right++) {
    const hub = log[right];

    if (hub === "|") {
      left = right + 1;
      continue;
    }

    // 첫 방문 위치가 0일 수도 있으므로 값의 존재 여부를 확인한다.
    const previous = lastSeen.get(hub);
    if (previous !== undefined && previous >= left) {
      left = previous + 1;
    }

    lastSeen.set(hub, right);
    best = Math.max(best, right - left + 1);
  }

  return best;
}
```

## 시간·공간 복잡도

- **시간 복잡도**: O(n) — 길이 `n`인 기록을 한 번 순회하며 문자마다 상수 번의 연산을 수행합니다.
- **공간 복잡도**: O(1) — 마지막 방문 위치를 저장하는 거점은 최대 26개입니다.

## 틀리기 쉬운 포인트

- `left`가 뒤로 가면 이미 제외한 중복이 다시 들어옵니다. `"ABBA"`에서 두 번째 `B`를 처리하면 `left`는 인덱스 `2`입니다. 마지막 `A`의 이전 위치 `0`은 구간 밖이므로 무시해야 합니다.
- `|`를 만나면 다음 구간은 `right + 1`에서 시작합니다. 이전 운행의 방문 위치는 모두 `left`보다 작으므로 `last_seen`을 비울 필요가 없습니다.
- 구간의 양 끝을 모두 포함하므로 길이는 `right - left + 1`입니다. `"A"`처럼 방문 기록이 하나뿐인 입력으로 확인할 수 있습니다.

## 유사 문제 패턴

- **종류가 최대 K개인 최장 연속 구간** — 종류별 개수를 저장하고, 종류가 K개를 초과하면 조건을 만족할 때까지 왼쪽 끝을 옮깁니다.
- **모든 사용자가 서로 다른 길이 K의 로그 구간 개수** — 각 오른쪽 끝에서 중복 없는 최장 구간의 길이를 구합니다. 그 길이가 K 이상이면 해당 위치에서 끝나는 길이 K의 구간 하나를 셉니다.