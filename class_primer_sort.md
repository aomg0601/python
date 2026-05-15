# 나이순 정렬 (paiza 클래스 입문)

## 문제
N명의 학생 정보(이름, 나이, 생일, 출신지)가 주어진다.
나이가 오름차순이 되도록 정렬해서 출력한다.

## 입력 형식
```
N
n_1 o_1 b_1 s_1
...
n_N o_N b_N s_N
```

## 풀이 코드
```python
n = int(input())
students = []
for _ in range(n):
    line = input().split()
    students.append(line)
students.sort(key=lambda x: int(x[1]))
for s in students:
    print(*s)
```

## 포인트
- `input().split()`으로 한 줄을 리스트로 저장
- `sort(key=lambda x: int(x[1]))`로 나이(x[1])를 숫자로 바꿔서 정렬
- lambda는 일반 함수로 대체 가능:
  ```python
  def get_age(x):
      return int(x[1])
  students.sort(key=get_age)
  ```
