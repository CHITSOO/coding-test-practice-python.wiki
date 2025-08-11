## 1. 입출력


```python
# 입력
n = int(input()) # 정수 입력
arr = list(map(int, input().split())) # 공백 구분 정수 리스트
a, b = map(int, input().split()) # 두 개 정수 입력
lines = [input().strip() for _ in range(n)] # 여러 줄 입력
rows_int = [list(map(int, input(),split())) for _ in range(n)] # N줄 정수 리스트

# 빠른 입력 (권장 : 대량 I/O)
import sys
input = sys.stdin.readline()
lines_fast = [sys.stdin.readline().rstrip() for _ in range(6)]

# 출력
print(a, b) # 공백 구분
print(f"{a} + {b} = {a+b}") # f-string
```