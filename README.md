# simple-calculator
simple calculator for simple operations
operation = input("enter an operation (+,-,*,/) : ")
x=float(input('enter the 1st number:'))
y=float(input('enter the 2nd number:'))
if operation == '+':
   print(x+y)
elif operation == '-':
   print(x-y)
elif operation == '*':
   print(x*y)
elif operation == '/':
   if y!=0:
       print(x/y) 
   else:
       print("undefined")
else:
   print("invalid operation!")
