# Matrix

## What even is Matrix?

In mathematics, a matrix is a rectangular array of numbers, symbols, or expressions, arranged in rows and columns. Each individual item in a matrix is called an element. Matrices are commonly used to represent systems of linear equations, as well as transformations of geometric objects in algebra, geometry, and computer graphics.<br>
<br>
Matrices are typically denoted by capital letters, with their entries specified by their position within the matrix. For example, a 3x3 matrix A might be written as:<br>
<br>
A = [a11 a12 a13<br>
a21 a22 a23<br>
a31 a32 a33]<br>
<br>
where a11, a12, a13, a21, a22, a23, a31, a32, and a33 are the entries of the matrix. The number of rows and columns in a matrix is known as its dimension. In this example, the matrix A has dimensions 3x3, meaning it has three rows and three columns.

### Creating a matrix

You can create a matrix in Smath using the Matrix class. Here's an example of how to create a matrix:

```swift
let matrix = Matrix(rows: 3, columns: 3, elements: [1, 2, 3, 4, 5, 6, 7, 8, 9])
```

This creates a 3x3 matrix with the elements [1, 2, 3, 4, 5, 6, 7, 8, 9].

### Accessing elements

You can access elements of a matrix using the [row, column]. Here's an example:

```swift
let element = matrix[1, 1]
```

This gets the element in the second row and second column of the matrix (which is 5 in this case).

### Matrix operations

sMath provides many matrix operations, including addition, subtraction, multiplication, and more.

#### Addition

```swift
let matrix1 = Matrix(rows: 2, columns: 2, elements: [1, 2, 3, 4])
let matrix2 = Matrix(rows: 2, columns: 2, elements: [5, 6, 7, 8])
let result = matrix1.add(matrix2)
//or
let result = matrix1 + matrix2
```

This creates two 2x2 matrices and adds them together to get a new 2x2 matrix.

#### Subtraction

```swift
let matrix1 = Matrix(rows: 2, columns: 2, elements: [1, 2, 3, 4])
let matrix2 = Matrix(rows: 2, columns: 2, elements: [5, 6, 7, 8])
let result = matrix1.subtract(matrix2)
//or
let result = matrix1 - matrix2
```

This creates two 2x2 matrices and subtracts them to get a new 2x2 matrix.

#### Multiplication

```swift
let matrix1 = Matrix(rows: 2, columns: 2, elements: [1, 2, 3, 4])
let matrix2 = Matrix(rows: 2, columns: 2, elements: [5, 6, 7, 8])
let result = matrix1.multiply(matrix2)
//or
let result = matrix1 * matrix2
```

This creates two 2x2 matrices and multiplies them to get a new 2x2 matrix.

#### Division

```swift
let matrix1 = Matrix(rows: 2, columns: 2, elements: [1, 2, 3, 4])
let matrix2 = Matrix(rows: 2, columns: 2, elements: [5, 6, 7, 8])
let result = matrix1.divide(matrix2)
//or
let result = matrix1 / matrix2
```

This creates two 2x2 matrices and divides them to get a new 2x2 matrix.

#### Power

```swift
let matrix1 = Matrix(rows: 2, columns: 2, elements: [1, 2, 3, 4])
let matrix2 = Matrix(rows: 2, columns: 2, elements: [5, 6, 7, 8])
let result = matrix1.power(matrix2)
//or
let result = matrix1 ^ matrix2
```

This creates two 2x2 matrices and raises the first matrix to the power of the second matrix to get a new 2x2 matrix.

#### Root

```swift
let matrix1 = Matrix(rows: 2, columns: 2, elements: [1, 2, 3, 4])
let matrix2 = Matrix(rows: 2, columns: 2, elements: [5, 6, 7, 8])
let result = matrix1.root(matrix2)
//or
let result = matrix1 % matrix2
```

This creates two 2x2 matrices and raises the first matrix to the root of the second matrix to get a new 2x2 matrix.

#### Square root

```swift
let matrix1 = Matrix(rows: 2, columns: 2, elements: [1, 2, 3, 4])
let result = matrix1.squareRoot()
//or
let result = %matrix1
```

> #### Scalars
> Each of these operations **(without square root)** can also be used with scalars. For example, you can do `matrix1 + 5` to add 5 to each element of the matrix.
> Scalar operations are like matrix operations, but they are easier to use.
> Matrix(rows: 2, columns: 2, elements: [1, 2, 3, 4]) + 5 is the same as Matrix(rows: 2, columns: 2, elements: [1, 2, 3, 4]) + Matrix(rows: 2, columns: 2, elements: [5, 5, 5, 5])

### Transpose

You can also transpose a matrix using the transpose() method. Here's an example:

```swift
let matrix = Matrix(rows: 2, columns: 3, elements: [1, 2, 3, 4, 5, 6])
let transposed = matrix.transpose()
// or
let transposed = ~matrix
```

This transposes a 2x3 matrix into a 3x2 matrix.

### Determinant

You can also calculate the determinant of a matrix using the determinant() method. Here's an example:

```swift
let matrix = Matrix(rows: 2, columns: 2, elements: [1, 2, 3, 4])
let determinant = matrix.determinant()
// or
let determinant = |matrix
```

This calculates the determinant of a 2x2 matrix.

### Inverse

You can also calculate the inverse of a matrix using the inverse() method. Here's an example:

```swift
let matrix = Matrix(rows: 2, columns: 2, elements: [1, 2, 3, 4])
let inverse = matrix.inverse()
// or
let inverse = !matrix
```

### Dot product

You can also calculate the dot product of two matrices using the dotProduct() method. Here's an example:

```swift
let matrix1 = Matrix(rows: 2, columns: 2, elements: [1, 2, 3, 4])
let matrix2 = Matrix(rows: 2, columns: 2, elements: [5, 6, 7, 8])
let dotProduct = matrix1.dot(matrix2)
// Dot product DOES NOT have an associated operator
```