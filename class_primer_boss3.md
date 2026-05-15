# 居酒屋 퇴점 관리 (paiza 클래스 입문 보스3)

## 문제
이전 맥주 페스 문제에서 퇴점(A) 규칙 추가.
- 전 고객: 소프트드링크, 식사 주문 가능
- 20세 이상: 술 주문 가능, 미만이면 취소
- 술 주문 이후 → 모든 식사 200엔 할인
- `0` → 맥주 (alcohol, 500엔)
- **`A` → 퇴점: 해당 고객의 회계 출력**
- 마지막에 퇴점한 총 인원수 출력

## 풀이 코드
```python
class Customer:
    def __init__(self, age):
        self.age = age
        self.total = 0
        self.ordered_alcohol = False
        self.left = False

    def order(self, kind, price):
        if self.left:
            return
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

left_count = 0
for _ in range(K):
    line = input().split()
    n = int(line[0])
    if line[1] == "A":
        print(customers[n - 1].total)
        customers[n - 1].left = True
        left_count += 1
    elif line[1] == "0":
        customers[n - 1].order("alcohol", 500)
    else:
        kind = line[1]
        price = int(line[2])
        customers[n - 1].order(kind, price)

print(left_count)
```

## ポイント
- `self.left = False` → 퇴점 여부 플래그 추가
- `line[1] == "A"` → 회계 출력 + 퇴점 처리 + 카운트
- 퇴점한 고객은 `if self.left: return`으로 이후 주문 무시
- 마지막에 `left_count` 출력
