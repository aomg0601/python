# 문자열의 출현 횟수 (paiza)

## 문제
문자열이 N개 주어진다.
각 문자열의 출현 횟수를 문자열의 사전순으로 출력한다.

## 입력 형식
```
N
S_1
S_2
...
S_N
```

## 출력 형식
```
S A
...
```
문자열 S와 출현 횟수 A를 사전순으로 개행 구분 출력.

## 풀이 코드
```python
n = int(input())
d = {}
for _ in range(n):
    s = input()
    if s in d:
        d[s] += 1
    else:
        d[s] = 1
for s in sorted(d):
    print(s, d[s])
```

## 포인트
- 딕셔너리로 문자열별 출현 횟수를 카운트
- `sorted(d)`로 키(문자열)를 사전순 정렬해서 출력
