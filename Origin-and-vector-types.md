Ravelin represents both points and vectors without distinction. However, Ravelin also treats points/vectors with and without frame information differently. The **Origin2x** and **Origin3x** types indicate the origin of a frame/pose and are not defined with respect to a frame. On the other hand, the **Vector2x** and **Vector3x** types indicate a point or vector defined with respect to a frame or pose and _thus carry frame information_. In other words, beware: **Origin2x** and **Origin3x** do not do any frame checking.

### Include files
    #include <Ravelin/Origin2d.h>
    #include <Ravelin/Origin2f.h>
    #include <Ravelin/Origin3d.h>
    #include <Ravelin/Origin3f.h>
    #include <Ravelin/Vector2d.h>
    #include <Ravelin/Vector2f.h>
    #include <Ravelin/Vector3d.h>
    #include <Ravelin/Vector3f.h>
