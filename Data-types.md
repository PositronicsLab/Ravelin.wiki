Ravelin can use exactly two floating-point data types: _float_ and _double_. Each class/type in Ravelin ends with either a 'f' or a 'd' to indicate that the type uses float or double (respectively).

Matrix and vector support is not provided for integers, longs, etc. Additionally, there is no simple conversion between one type and another. For example, the following is not supported:

    Origin3d x = Origin3f(1.0, 2.0, 3.0);
