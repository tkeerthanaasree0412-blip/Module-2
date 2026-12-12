## Name: Keerthanaa Sree T
## Reg No. : 212226040265

# Built-in Functions -Binary Conversion Using Built-in Functions in Python

## 🎯 Aim
To write a Python program to convert the number **16** into its **binary representation** using built-in Python functions.

## 🧠 Algorithm
1. Assign the value `16` to a variable `a`.
2. Use the built-in `bin()` function to convert the number to binary.
3. Print the result.

## 🧾 Program
```python
a = 16
print("Binary representation of", a, "is:", bin(a))
```

## Output

<img width="440" height="110" alt="image" src="https://github.com/user-attachments/assets/ee3b4b9c-3fd8-4b86-9d0e-521f198e97d9" />


## Result
The program converts `16` to its binary representation `0b10000` using `bin()`.

# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 🧾 Program
```python
def result(a, b):
    mod = a % b
    print("Modulo:", mod)
    return mod


num1 = int(input("Enter first integer: "))
num2 = int(input("Enter second integer: "))
result(num1, num2)
```

## Output

<img width="389" height="202" alt="image" src="https://github.com/user-attachments/assets/afbce471-5515-4b4e-a1b6-13861ca1b733" />


## Result
The program defines the `result` function and computes the remainder using the modulo operator `%`.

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


# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
```python
from math import factorial

rows = int(input("Enter the number of rows: "))

for n in range(rows):
    print(" " * (rows - n - 1), end="")
    for k in range(n + 1):
        val = factorial(n) // (factorial(k) * factorial(n - k))
        print(val, end=" ")
    print()
```

## Sample Output

<img width="337" height="285" alt="image" src="https://github.com/user-attachments/assets/d20180e2-d2e1-4aec-9034-4e1970bdd5bc" />


## Result
The program generates and prints Pascal's Triangle for the user-specified number of rows.


## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
```python
num = int(input("Enter a number: "))
temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + temp % 10
    temp = temp // 10

if rev == num:
    print(num, "is a palindrome.")
else:
    print(num, "is not a palindrome.")
```

## Output

<img width="315" height="187" alt="image" src="https://github.com/user-attachments/assets/01912ad5-d256-4324-afad-4800ae543522" />


## Result
The program reverses the digits of the entered number using a `while` loop and checks whether it is a palindrome.
