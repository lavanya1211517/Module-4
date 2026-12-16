# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program
import math

class cse:

    def mech(self, radius):
    
        return math.pi * (radius ** 2)

r = float(input("Enter the radius of the circle: "))

obj = cse()

area = obj.mech(r)

print(f"Area of the circle: {area:.2f}")
## Output
<img width="420" height="166" alt="image" src="https://github.com/user-attachments/assets/c6bb75d8-11b7-4913-8fc6-cc7085985a4d" />

## Result
Thus, the Python program using the cse class and mech method to compute the area of a circle was written, executed, and verified.
