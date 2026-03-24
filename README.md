# f-string
# 같은 자료형일 경우 map을 사용하지 않는다.
# 같은 자료형일 경우 input().split()
#문자열 안에 변수를 쉽게 넣기 위해 f-string 사용

X, Y = map(int, input().split()) 

print(f"{X} > {Y} == {X > Y}")
print(f"{X} >= {Y} == {X >= Y}")
print(f"{X} < {Y} == {X < Y}")
print(f"{X} <= {Y} == {X <= Y}")
