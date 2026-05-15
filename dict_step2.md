# 영소문자의 출현 횟수 (paiza)

## 문제
길이 N의 문자열 S가 주어진다.
S에 포함된 각 문자의 출현 횟수를 구해 a, b, ..., z 순서로
반각 스페이스 구분으로 1행에 출력한다.

## 입력 형식
```
N
S
```

## 풀이 코드
```python
n = int(input())
s = input()
count = [0] * 26
for c in s:
    count[ord(c) - ord('a')] += 1
print(*count)
```

## 포인트
- `ord(c) - ord('a')`로 알파벳을 0~25 인덱스로 변환
- `[0] * 26`으로 a~z 26자리 카운트 배열 생성
