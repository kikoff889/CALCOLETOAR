print("welcom")

num1 = int(input())
op = input("+" "-" "*" "/")
num2 = int(input())
if op == "+":
   result = num1 + num2
   
if op == "-":
   result =  num1 - num2
    
if op == "*":
   result = num1 * num2
   
if op == "/":
    if num2 == 0:
        print("Error! Cannot divide by zero")
    else:
        result = num1 / num2
print("Result:", result)
