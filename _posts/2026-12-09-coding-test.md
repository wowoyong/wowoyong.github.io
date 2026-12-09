---
title: "[코딩 테스트] 2026-12-09 — 단어 탐색 (격자)"
date: 2026-12-09 09:30:00 +0900
categories: [코딩 테스트]
tags: [coding-test, array, dfs]
---
## 오늘의 문제 선정 이유

> 오늘 Hacker News에 오른 물류 알고리즘에서 착안해, 이동 경로를 따라 작업 코드를 읽는 격자 탐색 문제를 골랐습니다.

## 문제 설명

창고 로봇이 선반을 돌며 작업 코드를 읽습니다. 창고 지도 `board`의 각 칸에는 알파벳 대문자가 하나씩 적혀 있습니다. 로봇은 아무 칸에서나 출발할 수 있고, 출발 칸의 글자부터 읽습니다.

로봇은 한 번에 상하좌우로 한 칸 이동합니다. 이동할 때마다 도착한 칸의 글자를 읽으며, 한 경로에서 같은 칸을 두 번 사용할 수 없습니다.

로봇은 방향을 최대 `k`번 바꿀 수 있습니다. 첫 이동은 방향 전환에 포함하지 않습니다. 예를 들어 오른쪽, 오른쪽, 아래쪽으로 이동하면 방향을 한 번 바꾼 것입니다.

읽은 글자를 순서대로 이어 붙여 `word`를 만들 수 있으면 `true`, 없으면 `false`를 반환하세요.

## 입출력 예시

```
입력: board = ["ABC", "BXA", "CDS"], word = "ABCDS", k = 1
출력: true
설명: 왼쪽 위 A에서 아래로 두 칸, 오른쪽으로 두 칸 이동하면 A, B, C, D, S를 읽는다. 방향은 한 번 바뀐다.
```

```
입력: board = ["ABC", "XXD", "XFE"], word = "ABCDEF", k = 1
출력: false
설명: 단어를 읽으려면 오른쪽 → 오른쪽 → 아래쪽 → 아래쪽 → 왼쪽으로 이동해야 한다. 방향 전환이 두 번 필요하다.
```

```
입력: board = ["AB"], word = "ABA", k = 1
출력: false
설명: 마지막 A를 읽으려면 출발 칸을 다시 사용해야 한다.
```

## 제약 조건

- `board`는 행마다 길이가 같은 문자열 배열입니다.
- 행 수와 열 수는 각각 1 이상 6 이하입니다.
- `word`의 길이는 1 이상 10 이하입니다.
- `board`와 `word`는 알파벳 대문자로만 이루어집니다.
- `k`는 0 이상 `word`의 길이 이하인 정수입니다.
- 시간 제한은 2초입니다.

## 풀이 접근법

### 핵심 아이디어

다음 글자가 같은 칸이 여러 개여도, 어느 칸을 고르느냐에 따라 남은 경로와 방향 전환 횟수가 달라집니다. DFS와 백트래킹을 사용하면 한 경로를 따라가 본 뒤 직전 선택으로 돌아와 다른 길을 시도할 수 있습니다. 이때 방문 표시도 함께 되돌려야 다른 경로에서 그 칸을 사용할 수 있습니다.

### 단계별 풀이 과정

1. 단어가 칸 수보다 길면 `false`를 반환합니다. 그 외에는 첫 글자와 같은 모든 칸을 출발 후보로 잡습니다.
2. DFS에는 현재 좌표, 방금 읽은 글자의 인덱스, 직전 이동 방향, 지금까지의 방향 전환 횟수를 전달합니다. 출발 칸에서는 직전 방향을 `-1`로 둡니다.
3. 마지막 글자까지 읽었다면 바로 성공입니다. 아직 글자가 남았다면 현재 칸을 방문 처리하고 상하좌우를 살핍니다. 격자 안에 있고, 방문한 적이 없고, 다음 글자와 일치하는 칸만 후보입니다.
4. 직전 방향이 있고 새 방향과 다르면 전환 횟수를 1 늘립니다. 새 횟수가 `k` 이하인 후보만 재귀 호출합니다.
5. 현재 칸의 탐색을 마치면 방문 표시를 해제합니다. 한 경로라도 성공하면 `true`를, 모든 출발 후보에서 실패하면 `false`를 반환합니다.

## 코드 풀이

### Python

```python
def solution(board, word, k):
    rows, cols = len(board), len(board[0])
    if len(word) > rows * cols:
        return False

    directions = [(-1, 0), (1, 0), (0, -1), (0, 1)]
    visited = [[False] * cols for _ in range(rows)]

    def dfs(row, col, index, prev_dir, turns):
        # 현재 칸의 글자는 이미 일치한다고 확인한 상태다.
        if index == len(word) - 1:
            return True

        visited[row][col] = True
        for direction, (dr, dc) in enumerate(directions):
            nr, nc = row + dr, col + dc
            if not (0 <= nr < rows and 0 <= nc < cols):
                continue
            if visited[nr][nc] or board[nr][nc] != word[index + 1]:
                continue

            next_turns = turns
            if prev_dir != -1 and direction != prev_dir:
                next_turns += 1
            if next_turns > k:
                continue

            if dfs(nr, nc, index + 1, direction, next_turns):
                visited[row][col] = False
                return True

        # 다른 경로가 이 칸을 사용할 수 있도록 되돌린다.
        visited[row][col] = False
        return False

    for row in range(rows):
        for col in range(cols):
            if board[row][col] == word[0] and dfs(row, col, 0, -1, 0):
                return True
    return False
```

### JavaScript

```javascript
function solution(board, word, k) {
  const rows = board.length;
  const cols = board[0].length;
  if (word.length > rows * cols) return false;

  const directions = [[-1, 0], [1, 0], [0, -1], [0, 1]];
  const visited = Array.from({ length: rows }, () => Array(cols).fill(false));

  function dfs(row, col, index, prevDir, turns) {
    // 현재 칸의 글자는 이미 일치한다고 확인한 상태다.
    if (index === word.length - 1) return true;

    visited[row][col] = true;
    for (const [direction, [dr, dc]] of directions.entries()) {
      const nr = row + dr;
      const nc = col + dc;
      if (nr < 0 || nr >= rows || nc < 0 || nc >= cols) continue;
      if (visited[nr][nc] || board[nr][nc] !== word[index + 1]) continue;

      let nextTurns = turns;
      if (prevDir !== -1 && direction !== prevDir) nextTurns++;
      if (nextTurns > k) continue;

      if (dfs(nr, nc, index + 1, direction, nextTurns)) {
        visited[row][col] = false;
        return true;
      }
    }

    // 다른 경로가 이 칸을 사용할 수 있도록 되돌린다.
    visited[row][col] = false;
    return false;
  }

  for (let row = 0; row < rows; row++) {
    for (let col = 0; col < cols; col++) {
      if (board[row][col] === word[0] && dfs(row, col, 0, -1, 0)) {
        return true;
      }
    }
  }
  return false;
}
```

## 시간·공간 복잡도

행 수를 `R`, 열 수를 `C`, 단어 길이를 `L`이라고 합니다.

- **시간 복잡도**: `O(R × C × 3^(L-1))` — 출발 후보는 최대 `R × C`개입니다. 첫 이동은 최대 4가지이고, 이후에는 직전 칸으로 돌아갈 수 없어 이동마다 최대 3가지로 갈라집니다.
- **공간 복잡도**: `O(R × C + L)` — 방문 배열에 `R × C`칸을 쓰고, 재귀 호출은 최대 `L`단계까지 쌓입니다.

## 틀리기 쉬운 포인트

- `k = 0`이어도 직선 이동은 가능합니다. 길이가 1인 단어라면 출발 칸만으로 완성할 수 있습니다.
- 방향 전환 횟수는 후보마다 따로 계산해야 합니다. 반복문에서 `turns` 자체를 늘리면 다음 후보가 앞선 후보의 전환 횟수를 물려받습니다.
- 방문 여부는 현재 경로에만 적용됩니다. 첫 번째 예시에서 오른쪽 `B`를 골라 실패해도, 출발 칸으로 돌아와 아래쪽 `B`부터 다시 시도해야 합니다.

## 유사 문제 패턴

- **장애물 격자의 경로 개수 세기** — 현재 경로에서 밟은 칸을 표시하고, 목적지에 도달할 때마다 개수를 더합니다.
- **제한 시간 안에 체크포인트 순회하기** — 연결된 지점을 따라가며 방문한 지점과 남은 시간을 관리합니다. 이동 시간이 부족한 후보는 건너뜁니다.