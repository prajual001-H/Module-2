# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their modulo using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 🧾 Program

```python
def result(a, b):
    print(a % b)

a = int(input("Enter first integer: "))
b = int(input("Enter second integer: "))

result(a, b)
```

## Output

```text
Enter first integer: 17
Enter second integer: 5
2
```

## Result
Thus, the Python program defining the `result(a, b)` function to calculate and display the modulo of two integer inputs using the `%` operator was written, executed, and verified successfully.
