# 딕셔너리 BOSS 문제 (paiza)

## 문제
N개의 문자열 S_1, ..., S_N과 Q개의 문자열 T_1, ..., T_Q가 주어진다.
각 T_i에 대해 S_j == T_i를 만족하는 최소의 j를 출력한다.
그런 j가 존재하지 않으면 -1을 출력한다.

## 입력 형식
```
N Q
S_1
S_2
...
S_N
T_1
T_2
...
T_Q
```

## 풀이 코드
```python
N, Q = map(int, input().split())
d = {}
for j in range(1, N + 1):
    s = input()
    if s not in d:
        d[s] = j
for _ in range(Q):
    t = input()
    print(d.get(t, -1))
```

## 포인트
- 딕셔너리에 최초 등장 인덱스만 저장 (`if s not in d`)
- `d.get(t, -1)`으로 없는 키는 -1 반환
- 리스트 탐색 O(N*Q) → 딕셔너리 조회 O(N+Q)로 효율적
