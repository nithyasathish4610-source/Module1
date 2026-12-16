# Conditional Statements in Python: Even or Odd Checker

## 🎯 Aim
To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

## 🧠 Algorithm
1. Get an input from the user.
2. Convert the input to an integer and store it in a variable `a`.
3. Use the modulo operator `%` to check if `a % 2 == 0`.
   - If true, print `"EVEN"`.
   - Else, print `"ODD"`.
4. End the program.

## 🧾 Program
a = int(input("Enter a number: "))

if a % 2 == 0: print("EVEN") else: print("ODD")
## Output
<img width="1332" height="485" alt="image" src="https://github.com/user-attachments/assets/14819c55-a119-4fb0-a54d-d69af29f05f9" />

## Result
Thus, the Python program to check whether a given number is even or odd using if...else conditional statements was successfully executed and verified.


# Ex 1:Datatypes-Boolean Expression Evaluation in Python

## 🎯 Aim
To write a Python program that evaluates and prints the results of boolean and arithmetic expressions involving `True` and `False`.

## 🧠 Algorithm
1. Set variable `a` to the result of the expression `0 == True`.
2. Set variable `b` to the result of the expression `False == False`.
3. Set variable `c` to the result of the expression `True + True`.
4. Set variable `d` to the result of the expression `False + 9`.
5. Print the value of `a` with the label "a is".
6. Print the value of `b` with the label "b is".
7. Print the value of `c` with the label "c:".
8. Print the value of `d` with the label "d:".

## 💻 Program
a = (0 == True) b = (False == False) c = True + True d = False + 9

print("a is", a) print("b is", b) print("c:", c) print("d:", d)



## Output
<img width="1130" height="312" alt="image" src="https://github.com/user-attachments/assets/71c5ef90-fb6a-481a-97bc-45d90c27c6ff" />

## Result
Thus, the Python program to evaluate Boolean and arithmetic expressions involving True and False was successfully executed and the results were verified.

# Datatypes-Character Literal in Python

## 🎯 Aim
To write a Python program that prints the characters `'T'` and `'a'` using character literals.

## 🧠 Algorithm
1. Print the character `'T'`.
2. Print the character `'a'`.

## 🧾 Program
print('T') print('a')
## Output
<img width="1147" height="342" alt="image" src="https://github.com/user-attachments/assets/3b6454e4-03d8-4f1d-8d5c-cd025b2cd2f8" />

## Result
Thus, the Python program to print the characters 'T' and 'a' using character literals was successfully executed and verified.

# 🧮 Datatypes-Complex Number Creation in Python

## 🎯 Aim
To write a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.

## 🧠 Algorithm
1. Read an integer input from the user and assign it to the variable `a` (real part).
2. Read another integer input from the user and assign it to the variable `b` (imaginary part).
3. Create a complex number `x` using the `complex(a, b)` function.
4. Print the complex number `x`.
5. Print the real part of `x` using `x.real`.
6. Print the imaginary part of `x` using `x.imag`.

## 💻 Program
a = int(input("Enter real part: ")) b = int(input("Enter imaginary part: "))

x = complex(a, b)

print("Complex number:", x) print("Real part:", x.real) print("Imaginary part:", x.imag)

## Output
<img width="1132" height="362" alt="image" src="https://github.com/user-attachments/assets/f45d8590-fa0d-4fe6-852a-efad9aafb320" />

## Result
Thus, the Python program to create a complex number using real and imaginary parts and display its values was successfully executed and verified.

# Datatypes-Read and Print a String in Python

## 🎯 Aim
To write a Python program to read a string from the user and then print it.

## 🧠 Algorithm
1. Assign a variable named `men_stepped_on_the_moon`.
2. Use `input()` to read a string from the user and store it in the variable.
3. Print the value stored in the variable.

## 🧾 Program
a = "Hello"
b = 'Python'

print(a)
print(b)
print(a + " " + b)

## Output
<img width="1316" height="387" alt="image" src="https://github.com/user-attachments/assets/09e50db7-6676-4409-a361-d23edef92d2d" />
## Result
Thus, the Python program to create, print, and concatenate two strings was successfully executed and verified.
