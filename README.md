import numpy as np

n,m = map(int,input("Enter the N x M size for the array: ").split())
a = np.array([list(map(int,input(f"enter the row {i+1} (size: {n} , {m}) (1st input): ").split())) for i in range(n)]).reshape(n,m)
b = np.array([list(map(int,input(f"enter the row {i+1} (size: {n} , {m}) (2nd input) :").split())) for i in range(n)]).reshape(n,m)

print(f"Addition: {np.add(a,b)}")
print(f"Subtraction: {np.subtract(a,b)}")
print(f"Multiplication: {np.multiply(a,b)}")
print(f"Division: {np.divide(a,b)}")
print(f"Modulus: {np.mod(a,b)}")
print(f"Power: {np.power(a,b)}")







