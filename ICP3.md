# ICP:3

# Class Id: 24

# Date: 09/09/2019

## Aim: Map-Reduce Program to perform the task of matrix multiplication.

## Input: We are giving a input file in the following format
![](https://github.com/sumanthssv1996/Big-Data-Programming-ICP/blob/master/ICP3/i.PNG)
### The name of the matrix, the row number, the column number, its value is indicated. We are giving 2 different matrices.

## Output: We receive the following output
![](https://github.com/sumanthssv1996/Big-Data-Programming-ICP/blob/master/ICP3/o.PNG)
### The result matrix we are going to get is in the format shown above the row number, the column number, it's value.

## Procedure:
### The input we have produced is done mapping with the logic shown below
![](https://github.com/sumanthssv1996/Big-Data-Programming-ICP/blob/master/ICP3/m.PNG)
### The end result is gonna have the format as ordered pairs such as ((i,k),[(M,j,mij),(M,j,mij),......,(N,j,njk),(N,j,njk),.....])

### The reduce phase is gonna take the output from the mapped phase and sorts the matrices and sums up the multiplication value from two pairs provided. And the product Matrix is generated.
![](https://github.com/sumanthssv1996/Big-Data-Programming-ICP/blob/master/ICP3/r.PNG)

## Conclusion: We have learnt to perform matrix multiplication with the help of map reduce on HDFS.

## [Source Code](https://github.com/sumanthssv1996/Big-Data-Programming-ICP/tree/master/ICP3/Matrixmultiplication)