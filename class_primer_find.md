# 나이로 학생 이름 찾기 (paiza 클래스 입문)

## 문제
N명의 학생 정보(이름, 나이, 생일, 출신지)가 주어진다.
나이 K가 주어지면 해당 나이의 학생 이름을 출력한다.

## 입력 형식
```
N
n_1 o_1 b_1 s_1
...
n_N o_N b_N s_N
K
```

## 풀이 코드
```python
n = int(input())
d = {}
for _ in range(n):
    name, old, birth, state = input().split()
    d[old] = name
k = input()
print(d[k])
```

## 포인트
- 딕셔너리에 나이를 키, 이름을 값으로 저장
- birth, state는 사용하지 않지만 split()으로 받아줘야 에러 안 남
- `d[k]`로 나이에 해당하는 이름을 바로 조회
