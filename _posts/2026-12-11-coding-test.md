---
title: "[코딩 테스트] 2026-12-11 — 섬의 개수 (그래프 DFS)"
date: 2026-12-11 09:30:00 +0900
categories: [코딩 테스트]
tags: [coding-test, array, stack, dfs]
---
## 오늘의 문제 선정 이유

> 오늘의 물류 알고리즘 트렌드에서 착안해, 원형 분류대의 연결 구조를 2차원 격자로 표현하고 DFS로 섬의 개수를 세는 문제를 골랐습니다.

## 문제 설명

물류 센터에는 같은 수의 칸을 가진 원형 분류대가 여러 층으로 쌓여 있습니다. 점검 시스템은 분류대를 한 지점에서 펼친 2차원 배열 `grid`를 제공합니다. 각 행은 한 층입니다. `1`은 고장 난 칸이고 `0`은 정상인 칸입니다.

고장 난 두 칸은 다음 조건 중 하나를 만족하면 연결됩니다.

- 같은 층에서 좌우로 이웃합니다. 분류대가 원형이므로 같은 행의 첫 열과 마지막 열도 이웃합니다.
- 바로 위층이나 아래층의 같은 열에 있습니다. 맨 위층과 맨 아래층 사이에는 별도의 연결이 없습니다.

연결된 고장 칸을 따라 서로 오갈 수 있으면 하나의 **섬**으로 셉니다. 대각선으로만 닿은 칸은 연결되지 않습니다. `grid`를 받아 섬의 개수를 반환하는 함수 `countIslands`를 작성하세요.

## 입출력 예시

```
입력: grid = [[1, 0, 0, 0, 1],
              [0, 0, 1, 0, 0],
              [1, 0, 1, 0, 1]]
출력: 3
설명: 첫 행의 양 끝은 한 섬입니다. 마지막 행의 양 끝도 한 섬입니다.
      두 섬 사이에는 정상 칸이 있습니다. 가운데 열의 1 두 개가 세 번째 섬입니다.
```

```
입력: grid = [[1],
              [0],
              [1],
              [1]]
출력: 2
설명: 첫 행의 1은 고립되어 있습니다. 아래쪽 두 행의 1은 세로로 연결됩니다.
      첫 행과 마지막 행을 직접 연결할 수는 없습니다.
```

## 제약 조건

- 행의 수 `R`과 열의 수 `C`는 각각 1 이상 500 이하입니다.
- 모든 행의 길이는 같으며, 각 칸의 값은 정수 `0` 또는 `1`입니다.
- 고장 난 칸이 없으면 `0`을 반환합니다.
- 시간 제한은 2초입니다. 메모리 제한은 256MB입니다.

## 풀이 접근법

### 핵심 아이디어

고장 칸 하나에서 시작한 DFS는 그 칸이 속한 섬 전체를 방문합니다. 따라서 이미 방문한 칸을 건너뛰면 DFS를 새로 시작한 횟수가 곧 섬의 개수입니다. 원형 구조는 좌우 이웃의 열 번호를 계산할 때만 반영하면 됩니다.

### 단계별 풀이 과정

1. `grid`와 같은 크기의 방문 배열을 만들고 섬의 개수를 `0`으로 둡니다.
2. 격자를 한 칸씩 훑습니다. 아직 방문하지 않은 `1`을 만나면 섬의 개수를 하나 늘립니다. 그 칸을 방문 처리하고 스택에 넣습니다.
3. 스택에서 칸을 하나 꺼내 상하좌우를 확인합니다. 행 번호가 범위를 벗어나면 건너뜁니다. 열 번호는 왼쪽이면 `(col - 1 + C) % C`, 오른쪽이면 `(col + 1) % C`로 계산합니다.
4. 이웃이 아직 방문하지 않은 `1`이면 방문 처리하고 스택에 넣습니다. 스택이 비면 섬 하나를 모두 찾은 것이므로 격자 순회를 이어갑니다. 순회가 끝나면 섬의 개수를 반환합니다.

## 코드 풀이

### Python

```python
def countIslands(grid):
    rows, cols = len(grid), len(grid[0])
    visited = [bytearray(cols) for _ in range(rows)]
    directions = [(-1, 0), (1, 0), (0, -1), (0, 1)]
    islands = 0

    for row in range(rows):
        for col in range(cols):
            if grid[row][col] == 0 or visited[row][col]:
                continue

            islands += 1
            visited[row][col] = 1
            stack = [(row, col)]

            while stack:
                r, c = stack.pop()

                for dr, dc in directions:
                    nr = r + dr
                    if not 0 <= nr < rows:
                        continue

                    # 열만 순환하므로 행에는 나머지 연산을 적용하지 않는다.
                    nc = (c + dc + cols) % cols
                    if grid[nr][nc] == 1 and not visited[nr][nc]:
                        # 여러 경로에서 같은 칸을 스택에 넣지 않도록 한다.
                        visited[nr][nc] = 1
                        stack.append((nr, nc))

    return islands
```

### JavaScript

```javascript
function countIslands(grid) {
  const rows = grid.length;
  const cols = grid[0].length;
  const visited = Array.from({ length: rows }, () => new Uint8Array(cols));
  const directions = [[-1, 0], [1, 0], [0, -1], [0, 1]];
  let islands = 0;

  for (let row = 0; row < rows; row++) {
    for (let col = 0; col < cols; col++) {
      if (grid[row][col] === 0 || visited[row][col]) continue;

      islands++;
      visited[row][col] = 1;
      const stack = [[row, col]];

      while (stack.length > 0) {
        const [r, c] = stack.pop();

        for (const [dr, dc] of directions) {
          const nr = r + dr;
          if (nr < 0 || nr >= rows) continue;

          // 첫 열에서 왼쪽으로 갈 때도 유효한 열 번호를 얻는다.
          const nc = (c + dc + cols) % cols;
          if (grid[nr][nc] === 1 && !visited[nr][nc]) {
            // 스택에 넣는 시점에 방문 처리한다.
            visited[nr][nc] = 1;
            stack.push([nr, nc]);
          }
        }
      }
    }
  }

  return islands;
}
```

## 시간·공간 복잡도

- **시간 복잡도**: O(R × C) — 격자 전체를 한 번 훑고, 각 고장 칸에서 이웃을 네 번 확인합니다.
- **공간 복잡도**: O(R × C) — 방문 배열은 격자와 크기가 같고, 스택에는 최대 R × C개의 칸이 들어갑니다.

## 틀리기 쉬운 포인트

- 첫 열의 왼쪽 이웃을 계산할 때 주의하세요. JavaScript에서 `-1 % 5`는 `-1`입니다. 열의 수를 먼저 더해야 마지막 열의 인덱스를 얻습니다.
- 행까지 순환시키면 맨 위와 맨 아래의 서로 다른 섬이 합쳐질 수 있습니다. 두 번째 예시가 이 실수를 잡아냅니다.
- 열이 하나면 좌우 이웃이 자기 자신입니다. 시작 칸도 스택에 넣기 전에 방문 처리해야 같은 칸을 다시 넣지 않습니다.

## 유사 문제 패턴

- **가장 큰 고장 구역 찾기** — DFS 한 번에서 꺼낸 칸 수가 그 섬의 넓이입니다. 섬마다 넓이를 구해 최댓값을 남깁니다.
- **양쪽 경계에 걸친 구역 찾기** — 격자에서 연결된 센서 구역을 탐색하며 첫 행과 마지막 행에 닿았는지 각각 기록합니다. 두 행에 모두 닿은 구역만 셉니다.
- **네트워크 그룹 세기** — 서버별 연결 목록이 주어지면 아직 방문하지 않은 서버에서 DFS를 시작합니다. 탐색을 시작한 횟수가 독립된 네트워크의 개수입니다.