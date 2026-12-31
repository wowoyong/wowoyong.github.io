---
title: "[코딩 테스트] 2026-12-31 — 섬의 개수 (격자 그래프 DFS)"
date: 2026-12-31 09:30:00 +0900
categories: [코딩 테스트]
tags: [coding-test, stack, dfs]
---
## 오늘의 문제 선정 이유

> 오늘 소개된 물류 알고리즘에서 착안해, 순환 컨베이어 벨트의 불량 구역을 격자에서 섬의 개수를 세는 문제로 만들었다.

## 문제 설명

물류 센터에서 순환 컨베이어 벨트를 한 바퀴 검사했다. 검사 결과는 `R`행 `C`열의 격자다. `1`은 불량 칸이고 `0`은 정상 칸이다.

열은 벨트가 회전하는 방향을 나타낸다. 벨트를 한 바퀴 펼쳐 기록했으므로 **같은 행의 첫 열과 마지막 열은 서로 이웃한다.** 행은 벨트의 폭을 나타내므로 첫 행과 마지막 행 사이에는 이런 연결이 없다.

상하좌우로 이웃한 불량 칸은 같은 구역에 속한다. 다른 불량 칸을 거쳐 이어진 칸도 같은 구역이다. 대각선으로만 닿은 칸은 연결되지 않는다. 정비팀이 점검할 불량 구역의 개수를 구하라.

첫 줄에 `R`과 `C`가 주어진다. 다음 `R`개 줄에는 각 행의 값 `C`개가 공백으로 구분되어 주어진다. 출력은 불량 구역의 개수인 정수 하나다.

## 입출력 예시

```
입력:
3 5
1 0 0 0 1
0 0 1 0 0
0 1 1 0 1

출력: 3
설명: 첫 행 양 끝의 1 두 개가 한 구역이다. 둘째 행의 1과 셋째 행 가운데의 1 두 개가 또 한 구역이다. 셋째 행 맨 오른쪽의 1은 혼자 한 구역을 이룬다.
```

```
입력:
3 4
1 0 0 0
0 0 0 1
1 0 0 0

출력: 3
설명: 서로 다른 행에 있는 첫 열과 마지막 열의 칸은 대각선으로만 닿는다. 첫 행과 마지막 행도 이어지지 않으므로 세 칸은 각각 다른 구역이다.
```

## 제약 조건

- `1 ≤ R, C ≤ 500`
- 각 칸의 값은 `0` 또는 `1`이다.
- 불량 칸이 없으면 `0`을 출력한다.
- 시간 제한은 2초, 메모리 제한은 256MB다.

## 풀이 접근법

### 핵심 아이디어

아직 방문하지 않은 `1`에서 DFS를 시작하면, 그 칸과 연결된 불량 구역 하나를 모두 방문할 수 있다. 따라서 DFS를 새로 시작한 횟수가 답이다. 왼쪽이나 오른쪽으로 벗어났을 때 열 번호만 반대쪽 끝으로 돌려주면, 벨트의 양 끝에 걸친 구역도 한 번에 탐색할 수 있다.

### 단계별 풀이 과정

1. 격자를 한 칸씩 훑는다. `0`은 건너뛴다. `1`을 만나면 새 구역을 발견한 것이므로 답을 1 늘린다.
2. 발견한 칸을 `0`으로 바꾸고 스택에 넣는다. 이 문제에서는 방문한 불량 칸을 다시 쓸 일이 없으므로 격자에 직접 표시할 수 있다.
3. 스택에서 칸을 하나 꺼내 상하좌우를 확인한다. 행 번호가 범위를 벗어나면 건너뛴다. 열 번호가 `-1`이면 `C - 1`로, `C`이면 `0`으로 바꾼다.
4. 이웃 칸이 `1`이면 즉시 `0`으로 바꾸고 스택에 넣는다. 스택이 비면 현재 구역의 탐색이 끝난다. 이어서 격자를 훑고 마지막에 답을 출력한다.

## 코드 풀이

### Python

```python
import sys


def count_regions(grid, rows, cols):
    directions = [(-1, 0), (1, 0), (0, -1), (0, 1)]
    regions = 0

    for row in range(rows):
        for col in range(cols):
            if grid[row][col] == 0:
                continue

            regions += 1
            grid[row][col] = 0
            stack = [(row, col)]

            while stack:
                r, c = stack.pop()

                for dr, dc in directions:
                    nr = r + dr
                    if not 0 <= nr < rows:
                        continue

                    # 열만 순환한다. Python에서는 -1 % cols가 cols - 1이다.
                    nc = (c + dc) % cols
                    if grid[nr][nc] == 1:
                        grid[nr][nc] = 0
                        stack.append((nr, nc))

    return regions


def main():
    read = sys.stdin.buffer.readline
    rows, cols = map(int, read().split())
    grid = [list(map(int, read().split())) for _ in range(rows)]
    print(count_regions(grid, rows, cols))


if __name__ == "__main__":
    main()
```

### JavaScript

```javascript
const fs = require("fs");

function countRegions(grid, rows, cols) {
  const directions = [[-1, 0], [1, 0], [0, -1], [0, 1]];
  const stack = [];
  let regions = 0;

  for (let row = 0; row < rows; row++) {
    for (let col = 0; col < cols; col++) {
      if (grid[row][col] === 0) continue;

      regions++;
      grid[row][col] = 0;
      stack.push([row, col]);

      while (stack.length > 0) {
        const [r, c] = stack.pop();

        for (const [dr, dc] of directions) {
          const nr = r + dr;
          if (nr < 0 || nr >= rows) continue;

          // 첫 열에서 왼쪽으로 갈 때도 나머지가 음수가 되지 않게 한다.
          const nc = (c + dc + cols) % cols;
          if (grid[nr][nc] === 1) {
            grid[nr][nc] = 0;
            stack.push([nr, nc]);
          }
        }
      }
    }
  }

  return regions;
}

const lines = fs.readFileSync(0, "utf8").trim().split(/\r?\n/);
const [rows, cols] = lines[0].trim().split(/\s+/).map(Number);
const grid = lines.slice(1).map(line => line.trim().split(/\s+/).map(Number));

console.log(countRegions(grid, rows, cols));
```

## 시간·공간 복잡도

- **시간 복잡도**: `O(R × C)` — 격자를 한 번 훑고, 각 불량 칸에서 이웃 네 곳을 한 번씩 확인한다.
- **공간 복잡도**: `O(R × C)` — 별도 방문 배열은 없지만, 최악의 경우 DFS 스택에 격자 크기에 비례하는 수의 칸이 쌓일 수 있다.

## 틀리기 쉬운 포인트

- **열만 순환한다.** 행에도 나머지 연산을 적용하면 예시 2에서 첫 행과 마지막 행의 불량 칸을 잘못 합치게 된다.
- **스택에 넣을 때 방문 표시를 한다.** `C = 1`이면 좌우 이웃이 자기 자신이고, `C = 2`이면 좌우 이웃이 같은 칸이다. 넣는 즉시 표시하면 어느 경우든 중복 처리를 막을 수 있다.
- **재귀 깊이를 주의한다.** 불량 칸이 긴 통로처럼 이어지면 DFS 호출도 그 길이만큼 깊어질 수 있다. 두 풀이 모두 명시적 스택을 사용한다.

## 유사 문제 패턴

- **가장 넓은 섬 찾기** — DFS 한 번에서 꺼낸 칸 수가 그 섬의 넓이다. 탐색이 끝날 때마다 최댓값을 갱신한다.
- **외부와 차단된 구역 세기** — 격자 가장자리에서 도달할 수 있는 칸을 먼저 방문 처리한다. 남은 칸에서 DFS를 시작한 횟수가 차단된 구역의 개수다.