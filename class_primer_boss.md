# 居酒屋 주문 관리 (paiza 클래스 입문 보스)

## 문제
- N명의 고객, K번의 주문
- 전 고객: 소프트드링크, 식사 주문 가능
- 20세 이상: 술(alcohol) 주문 가능
- 20세 미만이 술 주문 → 취소
- 술을 주문한 이후 → 모든 식사(food) 주문마다 200엔 할인

## 입력 형식
```
N K
a_1      (각 고객의 나이)
...
a_N
n_1 s_1 m_1   (고객번호, 종류, 가격)
...
n_K s_K m_K
```

## 풀이 코드
```python
class Customer:
    def __init__(self, age):
        self.age = age
        self.total = 0
        self.ordered_alcohol = False

    def order(self, kind, price):
        if kind == "alcohol":
            if self.age < 20:
                return  # 미성년자는 주류 주문 취소
            self.ordered_alcohol = True
            self.total += price
        elif kind == "food":
            if self.ordered_alcohol:
                self.total += price - 200  # 술 주문 이력 있으면 200엔 할인
            else:
                self.total += price
        else:  # softdrink
            self.total += price

N, K = map(int, input().split())
customers = []
for _ in range(N):
    age = int(input())
    customers.append(Customer(age))

for _ in range(K):
    line = input().split()
    n = int(line[0])
    kind = line[1]
    price = int(line[2])
    customers[n - 1].order(kind, price)

for c in customers:
    print(c.total)
```

## ポイント
- `Customer(age)` → 고객 객체 생성, 리스트에 추가
- `customers[n-1].order(kind, price)` → n번째 고객 찾아서 주문 메서드 호출
- `ordered_alcohol` 플래그로 술 주문 이력 관리 → 이후 food 할인 적용
- 20세 미만 alcohol 주문은 `return`으로 무시
