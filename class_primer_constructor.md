# 사원 클래스 - 생성자 (paiza 클래스 입문)

## 문제
이전 문제와 동일하지만 클래스(class)를 사용해서 풀어야 한다.
- `make number name` → 사원 생성
- `getnum n` → n번째 사원의 번호 출력
- `getname n` → n번째 사원의 이름 출력

## 풀이 코드
```python
class Employee:
    def __init__(self, number, name):
        self.number = number
        self.name = name
    def getnum(self):
        return self.number
    def getname(self):
        return self.name

n = int(input())
employees = []
for _ in range(n):
    line = input().split()
    if line[0] == "make":
        employees.append(Employee(line[1], line[2]))
    elif line[0] == "getnum":
        print(employees[int(line[1]) - 1].getnum())
    elif line[0] == "getname":
        print(employees[int(line[1]) - 1].getname())
```

## 포인트
- 클래스는 데이터를 이름표 붙여서 관리하는 것
- `__init__`은 생성자 — 인스턴스 만들 때 자동 호출
- 리스트 `emp[0]`보다 클래스 `emp.number`가 더 명확

## 클래스 개념 정리

### 클래스 = 설계도, 객체 = 실체
- 붕어빵 틀(클래스)로 붕어빵(객체)을 여러 개 찍어내는 것
- 틀 자체는 먹을 수 없고, 찍어낸 붕어빵이 실제로 쓰는 것

### self = 자기 자신
- `self`는 지금 만들어지고 있는 그 객체를 가리킴
- `self.number` = "나의 사번", `self.name` = "나의 이름"

### `Employee(int(line[1]), line[2])` 분해
```
line = "make 2742 mako".split()
# → ["make", "2742", "mako"]
#     line[0]  line[1]  line[2]

line[1]       → "2742"   (문자열)
int(line[1])  → 2742     (정수로 변환)
line[2]       → "mako"   (문자열)

Employee(2742, "mako")
# → __init__(self, number=2742, name="mako") 호출
# → self.number = 2742, self.name = "mako"
```

### employees 리스트 저장 구조
```
employees = [
    인덱스 0: Employee(number=2742, name="mako"),      ← 1번째
    인덱스 1: Employee(number=2782, name="taisei"),     ← 2번째
    인덱스 2: Employee(number=31,   name="megumi"),     ← 3번째
]
```
각 칸에 Employee 객체가 통째로 들어가고, 객체 안에 number와 name이 함께 묶여 있음

### 메서드 호출 시 self가 바뀜
```python
a = Employee(2742, "mako")
b = Employee(2782, "taisei")

a.getnumber()  → self가 a → 2742
b.getnumber()  → self가 b → 2782
```
