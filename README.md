# .Write-a-python-program-to-calculate-the-roots-of-a-given-quadratic-equation.
import math
a=int(input("Enter a:"))
b=int(input("Enter b:"))
c=int(input("Enter c:"))
d=(b*b) - (4*a*c)
if d>=0:
    print("Roots are:")
    x1=-b+math.sqrt(d)/(2*a)
    x2=-b-math.sqrt(d)/(2*a)
    print("X1= =",x1)
    print("X2= =",x2)
else:
    print("Roots are Imaginary.")

OUTPUT:

Enter a:10
Enter b:5
Enter c:2
Roots are Imaginary.


