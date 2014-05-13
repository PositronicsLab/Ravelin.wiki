Ravelin supports the following types of representations for orientation:
* 2D: rotation angle, 2x2 orientation matrix
* 3D: axis-angle, 3x3 orientation matrix, unit quaternion
Each type within a class (2D/3D) can be converted to any other type via simple assignment, for example: 
`Matrix3d R = AAngled(0,1,0,M_PI_2)`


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
