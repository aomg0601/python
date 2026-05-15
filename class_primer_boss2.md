# 居酒屋 맥주 페스 (paiza 클래스 입문 보스2)

## 문제
이전 居酒屋 문제에서 맥주 페스 규칙 추가.
- 전 고객: 소프트드링크, 식사 주문 가능
- 20세 이상: 술 주문 가능, 미만이면 취소
- 술 주문 이후 → 모든 식사 200엔 할인
- **맥주 페스**: 주문에 `0`이 오면 맥주(alcohol, 500엔)로 처리

## 입력 형식
```
N K
a_1 ... a_N (각 고객의 나이)
n_i o_i (주문: o_i가 0이면 맥주, 아니면 kind price)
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
                return
            self.ordered_alcohol = True
            self.total += price
        elif kind == "food":
            if self.ordered_alcohol:
                self.total += price - 200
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
    if line[1] == "0":
        customers[n - 1].order("alcohol", 500)
    else:
        kind = line[1]
        price = int(line[2])
        customers[n - 1].order(kind, price)

for c in customers:
    print(c.total)
```

## ポイント
- `line[1] == "0"` → 맥주 (alcohol 500엔으로 변환)
- 그 외는 이전 문제와 동일
- 오타 주의: `__init__`(inint 아님), `self.total = 0`(total 아님), `ordered_alcohol` 철자
