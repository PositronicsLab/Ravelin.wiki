## Data types

## Origin and Vector types
What's the difference?

### Include files
    #include <Ravelin/Origin2d.h>
    #include <Ravelin/Origin2f.h>
    #include <Ravelin/Origin3d.h>
    #include <Ravelin/Origin3f.h>
    #include <Ravelin/Vector2d.h>
    #include <Ravelin/Vector2f.h>
    #include <Ravelin/Vector3d.h>
    #include <Ravelin/Vector3f.h>

## Orientations
Ravelin supports the following types of representations for orientation:
* 2D: rotation angle, 2x2 orientation matrix
* 3D: axis-angle, 3x3 orientation matrix, unit quaternion
Each type within a class (2D/3D) can be converted to any other type via simple assignment, for example: `Matrix3d R = AAngled(0,1,0,M_PI_2)`


### Include files
    #include <Ravelin/AAngled.h>
    #include <Ravelin/AAnglef.h>
    #include <Ravelin/Quatd.h>
    #include <Ravelin/Quatf.h>
    #include <Ravelin/Rot2d.h>
    #include <Ravelin/Rot2f.h>
    #include <Ravelin/Matrix2d.h>
    #include <Ravelin/Matrix2f.h>
    #include <Ravelin/Matrix3d.h>
    #include <Ravelin/Matrix3f.h>

## Poses and transforms

### Include files
    #include <Ravelin/Pose2d.h>
    #include <Ravelin/Pose2f.h>
    #include <Ravelin/Pose3d.h>
    #include <Ravelin/Pose3f.h>
    #include <Ravelin/Transform2d.h>
    #include <Ravelin/Transform2f.h>
    #include <Ravelin/Transform3d.h>
    #include <Ravelin/Transform3f.h>

### Pose2 and Pose3

### Relative poses
updating relative poses

### Transform2 and Transform3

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