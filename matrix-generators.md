# Non-member matrix generators

There are some useful non-member functions available in `matrix` library that help you generate certain kind of matrices that might have special names too. Many of these matrix generator functions only work with `double` precision numbers.

Below are usage examples for some of these. It is usually recommended to use template parameters along with function calls to determine the data type but in cases where functions only generate `double` precision matrices they are not needed.

### Identity matrix
```cpp
//create a 3x3 integer identity matrix
matrix<double> I = eye<double>(3);
I.display("Identity(3x3):-");
```
Outputs
```bash
Identity(3x3):-
 1 0 0
 0 1 0
 0 0 1
```

### Diagonal matrix
`diagonal` creates a [diagonal matrix](https://en.wikipedia.org/wiki/Diagonal_matrix) with a specifica value in its principal diagonal.
```cpp
//create a 4x4 diagonal matrix with double values
matrix<double> diag = diagonal<double>(4, 3.5);
diag.display("diag(4x4):-");
```

Outputs

```bash
diag(4x4):-
 3.5   0   0   0
   0 3.5   0   0
   0   0 3.5   0
   0   0   0 3.5
```

### Triangular matrices
There are two utility functions to generate upper or lower triangular matrices. There are different identifiers for same functioanlities. Every function generates random values from gaussian distribution and populates the triangular matrix. These only produce `double` precision matrices. Also `std::complex` types are not supported yet.

#### Upper triangular
Three different function calls will be made to show UTM generation.
```cpp
// create 3x3 lower triangular matrix
upper_triangle_matrix(3).display("UTM(1):-");
utm(3).display("UTM(2):-");
triu(3).display("UTM(3):-");
```
Outputs
```bash
UTM(1):-
 -0.1451 -0.9964 -2.5098
       0 -1.5392 -0.0697
       0       0 -1.0688

UTM(2):-
 -0.6411 -0.9003  0.9932
       0  0.8671  -0.038
       0       0  0.8029

UTM(3):-
 -1.2511 -1.3852  0.4838
       0  0.7861 -0.9476
       0       0  0.5074
```

Will add more soon.