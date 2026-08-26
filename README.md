# Matrix Calculator

A simple console-based Java program to enter, display, and perform basic
operations on integer matrices using 2D arrays.

## Features

- Enter matrix dimensions and values from the console (Scanner)
- Display matrices in a clean, aligned column format
- Add two matrices of the same size
- Compute the sum of each row and each column
- Find the maximum, minimum, and average value in a matrix

## How to Run

\`\`\`bash
cd src
javac MatrixCalculator.java
java MatrixCalculator
\`\`\`

## Example

```
Enter number of rows: 2
Enter number of columns: 2

--- Enter Matrix A ---
A[0][0] = 11
A[0][1] = 12
A[1][0] = 13
A[1][1] = 14

--- Enter Matrix B ---
B[0][0] = 11
B[0][1] = 22
B[1][0] = 33
B[1][1] = 44

Matrix A:
   11   12
   13   14

Matrix B:
   11   22
   33   44

A + B:
   22   34
   46   58

Row sums of A:
Row 0: 23
Row 1: 27

Column sums of A:
Column 0: 24
Column 1: 26

Statistics of Matrix A:
Max: 14
Min: 11
Average: 12.5
```

## Complexity

Every operation visits each of the `rows * cols` elements a constant
number of times, so all operations run in O(rows x cols) time.

## What I Learned

- How to declare and use a fixed-size 2D array (`int[][]`) in Java
- Writing nested `for` loops to traverse rows and columns, and how the loop order changes depending on whether you're summing by row or by column
- The difference between Java's fixed-size arrays and Python's dynamic lists
- Java performs **integer division** when dividing two `int`s — you must explicitly cast to `double` to get a real average
- Using `System.out.printf("%5d", ...)` to align numbers into clean columns
- Closing a `Scanner` with `.close()` when done reading input

