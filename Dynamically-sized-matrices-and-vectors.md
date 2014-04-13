Dynamically sized matrices and vectors have their storage allocated at run-time. 

### Include files
    #include <Ravelin/VectorNd.h>
    #include <Ravelin/VectorNf.h>
    #include <Ravelin/MatrixNd.h>
    #include <Ravelin/MatrixNf.h>

### Resizing matrices and vectors
Matrices can be resized using `resize(rows,columns)` and vectors can be resized using `resize(length)`. If the size requires less memory than the current allocation, **memory is not reallocated.** This memory can be reclaimed using the `compress(.)` function.

### Iterators
Iterators permit the elements of matrices and vectors to be iterated over in an efficient manner toward use with STL algorithms. For example, one can compute the maximum element of a double-precision matrix:

    MatrixNd X(5, 6);
    ... // entries are determined here
    ColumnIteratord_const max_elm = std::max_element(X.column_iterator_begin(), X.column_iterator_end());
    std::cout << "Max element is: " << *max_elm << std::endl;

Two different types of iterators are provided: row iterators, e.g., `RowIteratord`, (that iterate over a matrix row by row) and column iterators, e.g., `ColumnIteratord` (that iterate over a matrix column by column). Iterators can be constant (e.g., `ColumnIteratord_const`) or non-constant (e.g., `ColumnIteratord`); only the latter type permits modifying the entries of the underlying matrix or vector.   

### Shared matrices and vectors
A matrix or vector is analogous to a _block_ or _segment_, respectively, in Eigen. Shared matrices and vectors can be constant or non-constant. The following shows how one can add two blocks together.

    MatrixNd X(10, 10), Y(10, 10);
    ...  // matrix values initialized here
    SharedConstMatrixNd Yblock = Y.block(3, 6, 0, 10);  // get block of rows 3..5 and columns 0..9
    X.block(0, 3, 0, 10) += Yblock;                     // add block of Y to X

### Copying rows, columns, and blocks

### Copying non-contiguous blocks
The `select(.)` matrix and vector functions allows one to copy or set rows, columns, or blocks of non-contiguous entries in a matrix. For example:

    std::list<unsigned> rows;
    MatrixNd source(5, 5), dest(3, 5);
    ... // initialize values of source here
    rows.push_back(0);
    rows.push_back(2);
    rows.push_back(4);
    source.select_rows(source.begin(), source.end(), dest);  // copy rows 0, 2, and 4

### Matrix/vector and matrix/matrix multiplication

### Matrix transposition
