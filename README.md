# задание 1
a = int(input("Введите a:"))
b = int(input("Введите b:"))
S = a * b
print(S)

# задание 2
a = int(input("Введите a:"))
b = int(input("Введите b:"))
c = int(input("Введите c:"))
if a + b > c and b + c > a and a + c > b:
    print("True")
else:
    print("False")
