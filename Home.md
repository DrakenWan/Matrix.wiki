# Matrix Library Wiki

## Introduction
The Matrix library provides a matrix class with various matrix operations The library is designed for numerical computations and supports common linear algebra operations and more are incoming. It aims to be user-friendly, efficient, and flexible. This documentation section will be expanded as more functionalities and features are added.

## Table of Contents
- [Installation](#installation)
- [Basic Usage](#basic-usage)
  - [Matrix Initialization](#matrix-initialization)
  - [Matrix Operations](#matrix-operations)
- [Standalone Functions](#standalone-functions)
  - [Eye](#identity-matrix)
  - [Diagonal](#diagonal-matrix)
  - [Random](#random-matrix)
- [File Operations](#file-operations)
- [Display Matrix](#display-a-matrix)
- [Examples](#examples)
- [Contribution](#contribution)

## Installation
1. You just need to clone or downloade the repository.
   ```bash
    git clone https://github.com/DrakenWan/Matrix
   ```
2. and include the matrix header file and get started. `#include "matrix.h"`

## Basic Usage

All the `Matrix` library variables and functions belong to the `linear` namespace.
You can either precede your program with `using namespace linear` or don't forget to add the `linear` namespace identifier with scope resolution (`::`) operator in front of every functionality belonging to the library. All the usage examples given below for reference assume we have gone with the former method.

### Matrix Initialization
```cpp
// create a 3x3 matrix of zeros
matrix<double> mat_zeros = zeros(3);

// create a 2x2 matrix with specific values
matrix<double> mat_values(2, 2, 1.5);

// create a matrix from a 2D std::vector
std::vector<std::vector<double>> data = {{1., 2.}, {3., 0.}};
matrix<double> mat_from_vector(data);

// initialize using iniatilizer list
matrix<double> mat_from_list = {{1., 5., 3.}, {2., 1.5, 3.}};
```

### Matrix Operations
```cpp
// Addition
matrix<double> C = mat_values + mat_zeros;

// Multiplication
matrix<double> D = mat_values & mat_zeros;

// Transpose of a matrix
std::vector<std::vector<double>> vec = {{1., 2., 3.}, {4., 5., 4.}};
matrix<double> E(vec); //creates a 2x3 matrix
matrix<double> transE = E.T();
// or
matrix<double> transE2 = ~E; // ~ is the operator for calculating transpose
```

## Standalone Functions

The library provides several standalone functions for either creating specific matrices or perform a matrix operations or linear algebra algorithm. Below is usage examples, as reference, for some of them.

### Identity matrix
```cpp
//Initialize a 3x3 identity matrix
matrix<double> Identity = eye<double>(3);
```
### Diagonal matrix
```cpp
//Initialize a 3x3 diagonal matrix with specific value
matrix<double> diagonal_mat = diagonal<double>(3, 2.0);
```

### Random matrix
```cpp
//Initialize a 3x3 matrix with value in range [0,1] from uniform normal distribution.
matrix<double> random_matrix = randomUniform(3);
```

## File Operations
The file operations member functions that help load or save a matrix into the filesystem. The file operations will be expanded soon. Currently, the code is rigid especially regarding save path and file extension type. The file extension of the saved matrix is '.trix' but it can be saved in any format in text format.
```cpp
// save matrix to a file
mat_values.saveMatrix("matrix_data");

//load matrix from file
matrix<double> loaded_matrix;
loaded_matrix.loadMatrix("matrix_data");
```

## Display a Matrix
You can use `display` member function to show the matrix contents. It takes a constant std::string as it's argument to display before the matrix. By default if you don't input any value it will print "Matrix:-" in the console.
```cpp
//defining a 2x2 float matrix
matrix<float> floatMat = {{1., 2.}, {0.5, 1.}};
floatMat.display("floatMat:-");
```

## Examples
This section will be expanded upon ASAP. Currently, the aim is to create a directory with all examples and link them here.

## Contribution
Contributions to the Matrix C++ library are welcome. Feel free to further customize or add specific details based on your library's features and structure.

### Opening an Issue

If you encounter a bug, have a suggestion, or need assistance, please open an issue on the [GitHub repository](https://github.com/DrakenWan/Matrix/issues). Provide detailed information about the problem or suggestion to help us understand and address it promptly.

### Making a Contribution

We encourage contributions to enhance the library. To contribute:

1. Fork the repository: [https://github.com/DrakenWan/Matrix/](https://github.com/DrakenWan/Matrix/).
2. Create a new branch for your changes: `git checkout -b feature/your-feature`.
3. Make your modifications and improvements.
4. Test your changes thoroughly.
5. Commit your changes: `git commit -m "Add your commit message here"`.
6. Push the changes to your fork: `git push origin feature/your-feature`.
7. Create a pull request on the [GitHub repository](https://github.com/yourusername/matrix-cpp-library/pulls) to propose your changes.

### Coding Guidelines

When contributing, follow the coding guidelines to maintain consistency and readability. Make sure to document new features and functions to help others understand and use them effectively.

Thank you for considering contributing to the Matrix C++ library! Your input and efforts make the library more robust and valuable for the community.

