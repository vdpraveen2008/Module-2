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
~~~
from math import factorial

rows = int(input("Enter the number of rows: "))

for n in range(rows):
    # Print spaces to shape the triangle
    print(" " * (rows - n - 1), end="")

    # Compute and print C(n, k) for each position in the row
    for k in range(n + 1):
        value = factorial(n) // (factorial(k) * factorial(n - k))
        print(value, end=" ")

    print()
~~~
## Sample Output
<img width="365" height="151" alt="750329418-eff1783c-0da0-4b56-b70f-7a494331b0a0" src="https://github.com/user-attachments/assets/580f9672-a7c2-4125-adb7-3d33da2db69c" />

## Result
Successfully wrote a Python program that generates Pascal's Triangle using numbers. The number of rows is accepted from the user.
