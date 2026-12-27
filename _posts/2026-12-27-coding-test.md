---
title: "[코딩 테스트] 2026-12-27 — 섬의 개수 (그래프 BFS)"
date: 2026-12-27 09:30:00 +0900
categories: [코딩 테스트]
tags: [coding-test, array, queue, bfs]
---
## 오늘의 문제 선정 이유
> 물류 알고리즘에 대한 오늘의 관심을 반영해, 원통형 저장 탱크의 검사 지도에서 연결된 결함을 세는 문제를 골랐다.

## 문제 설명

물류 창고에서 원통형 저장 탱크의 옆면을 검사했다. 검사 결과는 탱크의 옆면을 세로로 잘라 펼친 2차원 배열 `grid`로 주어진다. `1`은 결함이 발견된 칸이고, `0`은 정상인 칸이다.

변을 공유하는 두 결함 칸은 같은 섬에 속한다. **같은 행의 첫 열과 마지막 열도 변을 공유한다.** 지도를 다시 원통으로 말면 두 열이 맞닿기 때문이다. 첫 행과 마지막 행은 이어지지 않으며, 대각선으로만 닿은 칸도 서로 연결되지 않는다.

`grid`를 받아 결함 섬의 개수를 반환하는 함수 `count_islands`를 작성하라. JavaScript 함수명은 `countIslands`로 한다. 입력 배열은 수정해도 된다.

## 입출력 예시

```
입력: grid = [[1, 0, 0, 0, 1],
              [0, 0, 1, 0, 0],
              [1, 0, 1, 0, 1]]
출력: 3
설명: 첫 행의 양 끝이 한 섬이고, 마지막 행의 양 끝이 또 한 섬이다.
      가운데 열에서 세로로 붙은 두 칸이 세 번째 섬이다.
```

```
입력: grid = [[1, 0, 1],
              [0, 1, 0]]
출력: 2
설명: 첫 행의 두 결함은 원통의 경계에서 이어진다.
      둘째 행의 결함은 첫 행의 결함과 대각선으로만 닿아 별개의 섬이다.
```

```
입력: grid = [[1],
              [0],
              [1]]
출력: 2
설명: 열이 하나일 때 좌우 이웃은 자기 자신이다. 위아래 두 결함은 이어지지 않는다.
```

## 제약 조건

- 행의 수 `R`과 열의 수 `C`는 각각 1 이상 1,000 이하이다.
- 모든 행의 길이는 같고, 각 칸의 값은 정수 `0` 또는 `1`이다.
- 결함이 하나도 없으면 `0`을 반환한다.
- 시간 제한은 3초이다.

## 풀이 접근법

### 핵심 아이디어

한 결함 칸에서 BFS를 시작하면 그 칸과 같은 섬에 속한 결함을 모두 방문할 수 있다. 방문한 칸을 `0`으로 바꾸면, 지도를 훑다가 다시 발견한 `1`은 항상 새로운 섬의 시작점이다. 일반적인 격자 BFS에서 좌우 이웃을 구하는 방식만 바꾸면 원통의 연결 관계도 처리할 수 있다.

### 단계별 풀이 과정

1. 섬의 개수를 `0`으로 두고, 첫 행부터 모든 칸을 차례로 확인한다.
2. `1`을 만나면 섬의 개수를 하나 늘린다. 그 칸을 `0`으로 바꾸고 큐에 넣는다.
3. 큐에서 칸을 하나씩 꺼내 상하좌우 이웃을 확인한다. 위아래는 행 범위 안에서만 이동한다. 현재 열이 `c`이면 왼쪽 열은 `(c - 1 + C) % C`, 오른쪽 열은 `(c + 1) % C`이다.
4. 이웃이 `1`이면 즉시 `0`으로 바꾸고 큐에 넣는다. 큐가 비면 섬 하나를 전부 방문한 것이므로 지도 순회를 이어 간다. 순회를 마치면 섬의 개수를 반환한다.

## 코드 풀이

### Python

```python
from collections import deque


def count_islands(grid):
    rows = len(grid)
    cols = len(grid[0])
    islands = 0

    for row in range(rows):
        for col in range(cols):
            if grid[row][col] == 0:
                continue

            islands += 1
            grid[row][col] = 0
            queue = deque([(row, col)])

            while queue:
                r, c = queue.popleft()

                # 좌우 이웃만 원통의 반대쪽 끝으로 이어진다.
                neighbors = (
                    (r - 1, c),
                    (r + 1, c),
                    (r, (c - 1 + cols) % cols),
                    (r, (c + 1) % cols),
                )

                for nr, nc in neighbors:
                    if 0 <= nr < rows and grid[nr][nc] == 1:
                        # 큐에 넣기 전에 표시해 중복 방문을 막는다.
                        grid[nr][nc] = 0
                        queue.append((nr, nc))

    return islands
```

### JavaScript

```javascript
function countIslands(grid) {
  const rows = grid.length;
  const cols = grid[0].length;
  let islands = 0;

  // 한 칸을 행 * 열의 수 + 열로 저장한다. 큐는 섬마다 재사용한다.
  const queue = new Int32Array(rows * cols);

  for (let row = 0; row < rows; row++) {
    for (let col = 0; col < cols; col++) {
      if (grid[row][col] === 0) continue;

      islands++;
      grid[row][col] = 0;
      let head = 0;
      let tail = 0;
      queue[tail++] = row * cols + col;

      while (head < tail) {
        const cell = queue[head++];
        const r = Math.floor(cell / cols);
        const c = cell % cols;

        const neighbors = [
          [r - 1, c],
          [r + 1, c],
          [r, (c - 1 + cols) % cols],
          [r, (c + 1) % cols],
        ];

        for (const [nr, nc] of neighbors) {
          if (nr >= 0 && nr < rows && grid[nr][nc] === 1) {
            // 방문 표시를 먼저 하면 각 칸은 큐에 한 번만 들어간다.
            grid[nr][nc] = 0;
            queue[tail++] = nr * cols + nc;
          }
        }
      }
    }
  }

  return islands;
}
```

## 시간·공간 복잡도

- **시간 복잡도**: O(R × C) — 모든 칸을 순회하고, 각 결함 칸에서 이웃 네 곳을 한 번씩 확인한다.
- **공간 복잡도**: O(R × C) — BFS 큐가 사용하는 추가 공간의 상한이다. 방문 여부는 입력 배열에 기록한다.

## 틀리기 쉬운 포인트

- **좌우 경계와 상하 경계를 구분한다.** 행에도 나머지 연산을 적용하면 첫 행과 마지막 행에 있는 서로 다른 섬이 합쳐질 수 있다.
- **JavaScript에서 왼쪽 열을 계산할 때 `cols`를 더한다.** `c`가 `0`이고 `cols`가 `5`이면 `(c - 1) % cols`는 `-1`이다. `(c - 1 + cols) % cols`로 계산해야 마지막 열인 `4`를 얻는다.
- **방문 표시는 큐에 넣는 순간에 한다.** 열이 두 개면 한 칸의 왼쪽 이웃과 오른쪽 이웃이 같다. 첫 번째로 확인할 때 표시해야 같은 이웃을 두 번 넣지 않는다.

## 유사 문제 패턴

- **최대 섬 넓이 구하기** — BFS 한 번에 꺼낸 칸 수가 그 섬의 넓이다. 섬마다 넓이를 계산해 최댓값을 구한다.
- **외부와 차단된 빈 구역 세기** — 평면 지도에서 가장자리의 빈칸과 이어진 곳을 먼저 방문한다. 남은 빈칸에서 BFS를 몇 번 시작하는지 세면 차단된 구역 수를 구할 수 있다.