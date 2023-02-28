# Vector

## What is Vector?

In mathematics, a vector can be represented as a one-dimensional matrix with a single row of elements, which is also known as a row vector. A row vector can be defined as a mathematical object that represents a sequence of numbers arranged in a single row.<br>
<br>
For example, a row vector with three elements might be written as:<br>
<br>
v = [v1 v2 v3]<br>
<br>
where v1, v2, and v3 are the components of the vector. The order of the components is important and represents the order in which the vector elements are arranged.<br>
<br>
Vectors represented as row matrices can be added, subtracted, and multiplied by scalars in the same way as column vectors. Operations like vector addition and scalar multiplication can be performed element-wise, where the corresponding elements of the vectors are added or multiplied by the same scalar.<br>
<br>
In linear algebra, row vectors are often used to represent the coefficients of linear equations. For example, a system of linear equations can be represented as a matrix equation Ax = b, where A is a matrix, x is a column vector of unknowns, and b is a column vector of constants. The matrix A can also be represented as a row vector of row vectors, where each row represents the coefficients of one equation.<br>
<br>
Overall, row vectors are a useful mathematical tool for representing and manipulating sequences of numbers in a concise and structured way.<br>

### Creating a vector

You can create a vector in Smath using the Vector class. Here's an example of how to create a vector:

```swift
let vector = Vector(elements: [1, 2, 3])
```

This creates a vector with the elements [1, 2, 3].

### Accessing elements

You can access elements of a vector using the [index]. Here's an example:

```swift
let element = vector[1]
```

This gets the element in the second position of the vector (which is 2 in this case).

### Vector operations

sMath provides many vector operations, including addition, subtraction, multiplication, and more.

#### Addition

```swift
let vector1 = Vector(elements: [1, 2, 3])
let vector2 = Vector(elements: [4, 5, 6])
let result = vector1.add(vector2)
//or
let result = vector1 + vector2
```

This creates two vectors and adds them together to get a new vector.

#### Subtraction

```swift
let vector1 = Vector(elements: [1, 2, 3])
let vector2 = Vector(elements: [4, 5, 6])
let result = vector1.subtract(vector2)
//or
let result = vector1 - vector2
```

This creates two vectors and subtracts them to get a new vector.

#### Multiplication

```swift
let vector1 = Vector(elements: [1, 2, 3])
let vector2 = Vector(elements: [4, 5, 6])
let result = vector1.multiply(vector2)
//or
let result = vector1 * vector2
```

This creates two vectors and multiplies them to get a new vector.

#### Division

```swift
let vector1 = Vector(elements: [1, 2, 3])
let vector2 = Vector(elements: [4, 5, 6])
let result = vector1.divide(vector2)
//or
let result = vector1 / vector2
```

This creates two vectors and divides them to get a new vector.

#### Power

```swift
let vector = Vector(elements: [1, 2, 3])
let vector2 = Vector(elements: [4, 5, 6])
let result = vector.power(vector2)
//or
let result = vector ^ vector2
```

This creates two vectors and raises the first vector to the power of the second vector to get a new vector.

#### Root

```swift
let vector = Vector(elements: [1, 2, 3])
let vector2 = Vector(elements: [4, 5, 6])
let result = vector.root(vector2)
//or
let result = vector % vector2
```

This creates two vectors and raises the first vector to the root of the second vector to get a new vector.

#### Square root

```swift
let vector = Vector(elements: [1, 2, 3])
let result = vector.squareRoot()
//or
let result = %vector
```

This creates a vector and gets the square root of each element in the vector.

> #### Scalar operations
> Each of these operations **(without square root)** can also be used with scalars. For example, you can do `vector + 5` to add 5 to each element of the vector.
> Scalar operations are like vector operations, but they are easier to use.
> Vector(elements: [1, 2, 3]) + 5 is the same as Vector(elements: [1, 2, 3]) + Vector(elements: [5, 5, 5]).

### Filtering

You can filter a vector using the filter function. Here's an example:

```swift
let vector = Vector(elements: [1, 2, 3])
let result = vector.filter { $0 > 1 }
```

This creates a vector and filters it to get a new vector with only the elements greater than 1.

### Mapping

You can map a vector using the map function. Here's an example:

```swift
let vector = Vector(elements: [1, 2, 3])
let result = vector.map { $0 * 2 }
```

This creates a vector and maps it to get a new vector with each element multiplied by 2.

### Reducing

You can reduce a vector using the reduce function. Here's an example:

```swift
let vector = Vector(elements: [1, 2, 3])
let result = vector.reduce(0) { $0 + $1 }
```

This creates a vector and reduces it to get a new vector with each element added to the previous element.

### Sum

You can get the sum of a vector using the sum function. Here's an example:

```swift
let vector = Vector(elements: [1, 2, 3])
let result = vector.sum()
//or
let result = +vector
```

This creates a vector and gets the sum of all the elements in the vector.

### Mean

You can get the mean of a vector using the mean function. Here's an example:

```swift
let vector = Vector(elements: [1, 2, 3])
let result = vector.mean()
```

This creates a vector and gets the mean of all the elements in the vector.

### Standard deviation

You can get the standard deviation of a vector using the standardDeviation function. Here's an example:

```swift
let vector = Vector(elements: [1, 2, 3])
let result = vector.std()
```

This creates a vector and gets the standard deviation of all the elements in the vector.

###  Normalization

You can normalize a vector using the normalize function. Here's an example:

```swift
let vector = Vector(elements: [1, 2, 3])
let result = vector.normalize()
```

This creates a vector and normalizes it to get a new vector with the same direction but a magnitude of 1.

### Dot product

You can get the dot product of two vectors using the dot function. Here's an example:

```swift
let vector1 = Vector(elements: [1, 2, 3])
let vector2 = Vector(elements: [4, 5, 6])
let result = vector1.dot(vector2)
```

This creates two vectors and gets the dot product of them.

### Transpose

You can transpose a vector using the transpose function. Here's an example:

```swift
let vector = Vector(elements: [1, 2, 3])
let result = vector.transpose()
```

This creates a vector and transposes it to get a new vector with the same elements but in a different order.

### Vactor to matrix

You can convert a vector to a matrix using the toMatrix function. Here's an example:

```swift
let vector = Vector(elements: [1, 2, 3])
let result = vector.toMatrix()
```