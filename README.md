# python-keywords-notes
🐍 Python Keywords (Explained with Examples)

Python keywords are special reserved words that have predefined meanings. You cannot use them as variable names.

⭐ 1. Logical Operators
and – True only if both are true
print(5 > 2 and 10 > 5)  # True

or – True if at least one is true
print(5 > 10 or 10 > 5)  # True

not – Reverses True/False
print(not True)  # False

⭐ 2. Conditional Keywords
if – Start a condition
if 10 > 5:
    print("10 is bigger")

elif – Additional condition
marks = 70

if marks >= 90:
    print("A")
elif marks >= 60:
    print("B")

else – Runs if all conditions fail
age = 15

if age >= 18:
    print("Adult")
else:
    print("Minor")

⭐ 3. Loop Keywords
for – Loop through items
for x in [1, 2, 3]:
    print(x)

while – Loop until condition becomes false
count = 1
while count <= 3:
    print(count)
    count += 1

in – Membership check
print(3 in [1, 2, 3])  # True

⭐ 4. Function Keywords
def – Define a function
def greet():
    print("Hello!")

return – Return a value
def add(a, b):
    return a + b

lambda – Small anonymous function
square = lambda x: x * x
print(square(5))

⭐ 5. Object-Oriented Keywords
class – Define a class
class Dog:
    def bark(self):
        print("Bow bow!")

is – Identity comparison
a = None
print(a is None)  # True

⭐ 6. Import Keywords
import – Import module
import math
print(math.sqrt(16))

from – Import specific item
from math import pi
print(pi)

as – Alias naming
import math as m
print(m.sqrt(25))

⭐ 7. Error Handling Keywords
try, except, finally
try:
    x = int("abc")  # error
except:
    print("Error occurred")
finally:
    print("Always runs")

⭐ 8. Special Values
True, False – Boolean values
None – Represents no value
x = None
print(x)

⭐ 9. Scope Keywords
global – Use global variable inside function
x = 10
def change():
    global x
    x = 20
change()
print(x)  # 20

nonlocal – Modify variable from outer function
def outer():
    x = "outer"
    def inner():
        nonlocal x
        x = "inner"
    inner()
    print(x)
outer()

⭐ 10. Context Manager
with – Automatically handles setup/cleanup
with open("file.txt", "w") as f:
    f.write("Hello")
