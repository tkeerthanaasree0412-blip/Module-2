# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
```python
num1 = int(input("Enter first integer: "))
num2 = int(input("Enter second integer: "))

f = lambda a, b: a + b
print("Sum:", f(num1, num2))
```

## Output

<img width="349" height="196" alt="image" src="https://github.com/user-attachments/assets/e94d636f-7a1c-4059-8d78-6f9fbbb45a72" />

## Result
The program uses a lambda function to add two user-entered integers and prints the sum.
