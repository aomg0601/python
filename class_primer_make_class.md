# 사원 클래스 만들기 (paiza 클래스 입문)

## 문제
make, getnum, getname 명령에 따라 사원을 생성하고 조회한다.
- `make number name` → 사원 생성
- `getnum n` → n번째 사원의 번호 출력
- `getname n` → n번째 사원의 이름 출력

## 입력 형식
```
N
S_1
...
S_N
```

## 풀이 코드
```python
n = int(input())
employees = []
for _ in range(n):
    line = input().split()
    if line[0] == "make":
        employees.append([line[1], line[2]])  # [number, name]
    elif line[0] == "getnum":
        print(employees[int(line[1]) - 1][0])
    elif line[0] == "getname":
        print(employees[int(line[1]) - 1][1])
```

## 포인트
- `input().split()`으로 한 줄을 리스트로 만들어서 명령 구분
- `line[0]`으로 명령 종류 판별 (make/getnum/getname)
- 사원을 `[number, name]` 리스트로 저장
- n번째는 1부터 시작이므로 인덱스에 -1 필요
