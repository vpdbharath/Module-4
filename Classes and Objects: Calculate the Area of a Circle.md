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
r = float(input("Enter the radius of the circle: "))

class cse:
    def mech(self, r):
        area = 3.14159 * r * r
        print("Area of the circle:", area)

obj = cse()
obj.mech(r)

## Output
Enter the radius of the circle: 5
Area of the circle: 78.53975
## Result
The program defined a class cse with a method mech that calculates the area of a circle using the formula Area = π × r². An object of the class was created, and the method was called with the radius entered by the user. For a radius of 5, the area was 3.14159 × 5 × 5 = 78.53975. Thus, the program was executed successfully and the output was verified.
