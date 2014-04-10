### Include files
    #include <Ravelin/VectorNd.h>
    #include <Ravelin/VectorNf.h>
    #include <Ravelin/MatrixNd.h>
    #include <Ravelin/MatrixNf.h>



### Resizing matrices and vectors
Matrices can be resized using `resize(rows,columns)` and vectors can be resized using `resize(length)`. If the size requires less memory than the current allocation, **memory is not reallocated.** This memory can be reclaimed using the `compress(.)` function.

### Iterators

### Copying rows, columns, and blocks

### Copying non-contiguous blocks

### Matrix/vector and matrix/matrix multiplication

### Shared matrices and vectors

### Matrix transposition
