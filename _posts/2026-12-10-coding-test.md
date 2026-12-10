---
title: "[코딩 테스트] 2026-12-10 — 행렬 90도 회전"
date: 2026-12-10 09:30:00 +0900
categories: [코딩 테스트]
tags: [coding-test]
---
## 오늘의 문제 선정 이유

> 물류 경로 최적화에 대한 관심을 반영해, 창고 지도를 회전하며 좌표 변환과 제자리 갱신을 함께 연습하는 문제를 골랐다.

## 문제 설명

물류 센터의 전광판은 창고 지도를 `N×N` 행렬 `board`로 표시한다. 각 칸의 정수는 해당 구역의 색상 번호다. 여러 칸이 같은 색상을 쓸 수 있다.

전광판의 표시 방향이 바뀌었다. `board`를 시계 방향으로 90도 회전하고, **회전 전과 비교해 색상이 달라진 칸의 수**를 반환하는 함수 `rotateBoard(board)`를 작성하라.

행렬은 전달받은 객체 안에서 직접 수정해야 한다. 두 번째 행렬이나 한 행을 복사할 공간은 사용할 수 없다. 칸의 색상이 달라졌는지는 같은 행, 같은 열에서 비교한다.

## 입출력 예시

```
입력: board = [[1, 2, 1],
               [0, 9, 2],
               [0, 0, 1]]
출력: 4
설명: 회전 후 board는 [[0, 0, 1], [0, 9, 2], [1, 2, 1]]이다.
      첫째 행에서 두 칸, 셋째 행에서 두 칸의 색상이 달라졌다.
```

```
입력: board = [[3, 5],
               [5, 3]]
출력: 4
설명: 회전 후 board는 [[5, 3], [3, 5]]이다. 네 칸 모두 색상이 달라졌다.
```

```
입력: board = [[7]]
출력: 0
설명: 한 칸짜리 지도의 중앙은 회전해도 그대로다.
```

## 제약 조건

- `1 ≤ N ≤ 1,000`
- `board`의 각 행은 길이가 `N`이며 서로 독립적으로 수정할 수 있다.
- 각 색상 번호는 `0` 이상 `10⁹` 이하인 정수다.
- 추가 공간은 `O(1)`만 사용할 수 있다.
- 시간 제한은 2초다.

## 풀이 접근법

### 핵심 아이디어

한 칸을 시계 방향으로 90도씩 네 번 옮기면 원래 자리로 돌아온다. 따라서 서로 자리를 주고받는 네 칸의 값을 먼저 읽으면, 원본 행렬을 복사하지 않고도 각 칸의 기존 색상과 들어올 색상을 비교할 수 있다. 이 네 칸을 한 묶음으로 회전한 뒤 다음 묶음으로 넘어간다.

### 단계별 풀이 과정

1. 가장 바깥 테두리부터 시작한다. 현재 테두리의 첫 인덱스를 `first`, 마지막 인덱스를 `last = N - 1 - first`로 둔다.
2. 위쪽 변에서 열 `i`를 `first`부터 `last - 1`까지 고른다. `(행, 열)`이 `(r, c)`인 칸은 회전하면 `(c, N - 1 - r)`로 간다. 이 규칙을 반복하면 한 묶음의 좌표는 다음과 같다.

   | 위치 | 좌표 | 이 자리에 들어올 값 |
   |---|---|---|
   | 위 | `(first, i)` | 기존 왼쪽 값 |
   | 오른쪽 | `(i, last)` | 기존 위쪽 값 |
   | 아래 | `(last, N - 1 - i)` | 기존 오른쪽 값 |
   | 왼쪽 | `(N - 1 - i, first)` | 기존 아래쪽 값 |

3. 네 값을 변수에 저장한다. 표의 각 위치에서 기존 값과 들어올 값이 다르면 개수를 1 늘린다. 그런 다음 네 칸에 새 값을 쓴다.
4. 위쪽 변을 다 처리하면 `first`를 1 늘려 안쪽 테두리로 이동한다. 테두리 `⌊N/2⌋`개를 처리하면 끝난다. 홀수 크기의 중앙 칸은 움직이지 않는다.

## 코드 풀이

### Python

```python
def rotateBoard(board):
    n = len(board)
    changed = 0

    for first in range(n // 2):
        last = n - 1 - first

        # 오른쪽 위 모서리는 첫 묶음에 포함되므로 시작점에서 제외한다.
        for i in range(first, last):
            opposite = n - 1 - i
            top = board[first][i]
            right = board[i][last]
            bottom = board[last][opposite]
            left = board[opposite][first]

            # 각 비교 결과는 색상이 다르면 1, 같으면 0으로 더해진다.
            changed += (top != left)
            changed += (right != top)
            changed += (bottom != right)
            changed += (left != bottom)

            board[first][i] = left
            board[i][last] = top
            board[last][opposite] = right
            board[opposite][first] = bottom

    return changed
```

### JavaScript

```javascript
function rotateBoard(board) {
  const n = board.length;
  let changed = 0;

  for (let first = 0; first < Math.floor(n / 2); first++) {
    const last = n - 1 - first;

    // 오른쪽 위 모서리는 첫 묶음에 포함되므로 시작점에서 제외한다.
    for (let i = first; i < last; i++) {
      const opposite = n - 1 - i;
      const top = board[first][i];
      const right = board[i][last];
      const bottom = board[last][opposite];
      const left = board[opposite][first];

      // 들어올 색상이 기존 색상과 다른 칸만 센다.
      changed += Number(top !== left);
      changed += Number(right !== top);
      changed += Number(bottom !== right);
      changed += Number(left !== bottom);

      board[first][i] = left;
      board[i][last] = top;
      board[last][opposite] = right;
      board[opposite][first] = bottom;
    }
  }

  return changed;
}
```

## 시간·공간 복잡도

- **시간 복잡도**: `O(N²)` — 중앙을 제외한 각 칸을 한 묶음에서 한 번씩 처리한다.
- **공간 복잡도**: `O(1)` — 행렬 크기와 관계없이 네 칸의 값과 고정된 수의 변수만 저장한다.

## 틀리기 쉬운 포인트

- `i`의 범위에 `last`를 포함하면 네 모서리를 두 번 회전한다. 오른쪽 위 모서리는 `i = first`일 때 이미 오른쪽 위치로 처리했다.
- 회전 방향은 위 → 오른쪽 → 아래 → 왼쪽이다. 위 칸에 들어오는 값은 기존 왼쪽 값이다. `2×2` 행렬에 서로 다른 네 값을 넣어 보면 방향 오류를 찾기 쉽다.
- 네 값이 이동해도 색상이 달라진 칸은 0개일 수 있다. 바깥 칸이 전부 같은 색이면 중앙의 색상과 관계없이 반환값은 `0`이다.

## 유사 문제 패턴

- **행렬의 180도 회전** — `(r, c)`와 `(N - 1 - r, N - 1 - c)`가 한 쌍을 이룬다. 각 쌍을 한 번씩 교환한다.
- **정사각 행렬의 제자리 전치** — 주대각선 위쪽만 순회하며 `(r, c)`와 `(c, r)`를 교환한다. 각 묶음에서 시작점 하나만 고른다는 원리가 같다.