## Data types

## Origin and Vector types

## Orientations

## Poses and transforms



## Spatial quantities and spatial arithmetic

### Include files
    #include <Ravelin/SAcceld.h>
    #include <Ravelin/SAccelf.h>
    #include <Ravelin/SVelocityd.h>
    #include <Ravelin/SVelocityf.h>
    #include <Ravelin/SForced.h>
    #include <Ravelin/SForcef.h>
    #include <Ravelin/SMomentumd.h>
    #include <Ravelin/SMomentumf.h>
    #include <Ravelin/SpatialRBInertiad.h>
    #include <Ravelin/SpatialRBInertiaf.h>
    #include <Ravelin/SpatialABInertiad.h>
    #include <Ravelin/SpatialABInertiaf.h>

### Spatial velocities and accelerations

### Spatial forces and omenta

### Spatial rigid body inertias and articulated body inertias

## Fixed sized matrices

### Include files
    #include <Ravelin/Matrix2d.h>
    #include <Ravelin/Matrix2f.h>
    #include <Ravelin/Matrix3d.h>
    #include <Ravelin/Matrix3f.h>

## Dynamically sized matrices and vectors


### Include files
    #include <Ravelin/VectorNd.h>
    #include <Ravelin/VectorNf.h>
    #include <Ravelin/MatrixNd.h>
    #include <Ravelin/MatrixNf.h>



### Resizing matrices and vectors

### Iterators

### Copying rows, columns, and blocks

### Copying non-contiguous blocks

### Matrix/vector and matrix/matrix multiplication

### Shared matrices and vectors

### Matrix transposition

## Linear algebra

### Tridiagonal solving

### Symmetric positive-definite factorization and systems

### LDL^T factorization, inversion, and solving

### LU factorization, inversion, and solving

### Eigenvalue and eigenvector computation

### QR factorization and solving

### SVD, least squares, and pseudo-inversion

### Computing matrix rank and condition number

### Nullspace computation

## Exceptions

* DataMismatchException
* MissizeException
* InvalidIndexException
* FrameException
* InvalidTransformException
* SingularException
* NonsquareMatrixException
* NumericalException