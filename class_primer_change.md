# 학생 이름 변경 (paiza 클래스 입문)

## 문제
N명의 학생 정보(이름, 나이, 생일, 출신지)가 주어진다.
K번의 이름 변경(번호, 새 이름)을 적용한 뒤 전체를 출력한다.

## 입력 형식
```
N K
n_1 o_1 b_1 s_1
...
n_N o_N b_N s_N
a_1 nn_1
...
a_K nn_K
```

## 풀이 코드
```python
n, k = map(int, input().split())
students = []
for _ in range(n):
    line = input().split()
    students.append(line)
for _ in range(k):
    a, nn = input().split()
    students[int(a) - 1][0] = nn
for s in students:
    print(*s)
```

## 포인트
- `students[int(a) - 1][0] = nn`로 해당 번호 학생의 이름을 변경
- 번호가 1부터 시작이므로 -1 해서 인덱스로 변환
- 리스트에 저장해서 순서대로 변경 및 출력
