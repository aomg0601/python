# A→B→C 딕셔너리 체인 문제 (paiza C랭크)

## 문제
A그룹의 i번이 B그룹의 j번에게 일을 맡기고,
B그룹의 j번이 C그룹의 k번에게 일을 맡긴다.
A그룹의 각 사람의 일이 최종적으로 C그룹의 누구에게 가는지를
A의 번호가 작은 순서대로 출력한다.

## 입력 형식
```
p q r
i_1 j_1
...
i_p j_p
j'_1 k_1
...
j'_q k_q
```

## 풀이 코드
```python
p, q, r = map(int, input().split())

a_to_b = {}
for _ in range(p):
    i, j = map(int, input().split())
    a_to_b[i] = j

b_to_c = {}
for _ in range(q):
    j, k = map(int, input().split())
    b_to_c[j] = k

for i in sorted(a_to_b):
    print(i, b_to_c[a_to_b[i]])
```

## 포인트
- 딕셔너리 2개로 A→B, B→C 관계를 각각 저장
- `b_to_c[a_to_b[i]]`로 A→B→C를 2단계로 따라감
- `sorted(a_to_b)`로 A의 번호가 작은 순서대로 출력
