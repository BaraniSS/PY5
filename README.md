# LU Decomposition 

## AIM:
To write a program to find the LU Decomposition of a matrix.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
1.Take matrix input from the user and convert it to a NumPy array.
2.Apply LU decomposition using scipy.linalg.lu() to get P, L, and U.

3.Extract the L (lower) and U (upper) triangular matrices.

4.Print the L and U matrices 

## Program:
(i) To find the L and U matrix
```
'''Program to find L and U matrix using LU decomposition.
Developed by: BARANI SS
RegisterNumber: 212224230032
'''
import numpy as np
from scipy .linalg import lu
matrix=np.array(eval(input()))
P,L,U=lu(matrix)
print(L)
print(U)
```
(ii) To find the LU Decomposition of a matrix
```
'''Program to solve a matrix using LU decomposition.
Developed by: BARANI SS
RegisterNumber: 212224230032
'''

# To print X matrix (solution to the equations)
import numpy as np
from scipy.linalg import lu_factor, lu_solve
A=np.array(eval(input()))
B=np.array(eval(input()))
lu,pv=lu_factor(A)
result= lu_solve((lu,pv),B)
print(result)
```

## Output:
(i) To find the L and U matrix

<img width="1182" height="920" alt="Screenshot 2025-09-30 101534" src="https://github.com/user-attachments/assets/cb2876ac-679a-48d2-8595-c8559a18257b" />


(ii) To find the LU Decomposition of a matrix

<img width="1189" height="756" alt="Screenshot 2025-09-30 101544" src="https://github.com/user-attachments/assets/c2540073-a1dc-4616-b0fb-d8005c352a6f" />




## Result:
Thus the program to find the LU Decomposition of a matrix is written and verified using python programming.

