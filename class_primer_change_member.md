# 사원 클래스 - 멤버 변경 (paiza 클래스 입문)

## 문제
사원 클래스에 change_num, change_name 메서드를 추가하여 사원 정보를 변경할 수 있게 한다.
- `make number name` → 사원 생성
- `getnum n` → n번째 사원의 번호 출력
- `getname n` → n번째 사원의 이름 출력
- `change_num n newnum` → n번째 사원의 번호를 newnum으로 변경
- `change_name n newname` → n번째 사원의 이름을 newname으로 변경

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

    def change_num(self, number):
        self.number = number

    def change_name(self, name):
        self.name = name

n = int(input())
employees = []
for _ in range(n):
    line = input().split()
    if line[0] == "make":
        employees.append(Employee(int(line[1]), line[2]))
    else:
        index = int(line[1]) - 1
        if line[0] == "getnum":
            print(employees[index].getnum())
        elif line[0] == "getname":
            print(employees[index].getname())
        elif line[0] == "change_num":
            employees[index].change_num(int(line[2]))
        else:
            employees[index].change_name(line[2])
```

## ポイント
- make以外の命令は全て index が必要 → else で一度だけ計算して共有
- change_num / change_name は self.number / self.name を上書きするだけ
- メソッド名のタイポ注意（chane_name → change_name）
