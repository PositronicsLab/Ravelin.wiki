Ravelin considers _poses_ (an identical concept to a _frame_), which is a translation and orientation in 2D or 3D. Poses can be defined with respect to another pose using the `rpose` field of the pose (which points to another pose using a `shared_ptr`); if the pose is defined with respect to the global frame, the pointer should be null.

If pose A is to be referenced by pose B, pose A should be setup using a `shared_ptr`. 

### Include files
    #include <Ravelin/Pose2d.h>
    #include <Ravelin/Pose2f.h>
    #include <Ravelin/Pose3d.h>
    #include <Ravelin/Pose3f.h>
    #include <Ravelin/Transform2d.h>
    #include <Ravelin/Transform2f.h>
    #include <Ravelin/Transform3d.h>
    #include <Ravelin/Transform3f.h>

### Circular pose references

Circular pose references (A relative to B relative to C relative to A) is not supported for two reasons: the `shared_ptr` reference counting will not work properly (meaning memory will not be freed)and the algorithm that computes transformations between poses will not terminate.

### Converting between poses

Converting quantities (for example, points, vectors, inertias) between poses can conceivably be computationally intense. A common link must be established between the poses such that conversion is possible. The algorithm for finding this link **proceeds in the following manner.** Given that the process is potentially computationally intensive, the computationally expense can be mitigated in the following ways: 1) the user can keep from creating long chains of poses; 2) the user can break the chain using `update_relative_pose(.)` (see below); or 3) a Transform2/3 can be used to compute the transformation between two poses (see below). 

### Pose2 and Pose3

### Relative poses
updating relative poses

### Transform2 and Transform3

Transform objects provide a fast transformation between two poses. These objects are particularly useful (yielding computational efficiency) if the source and/or target pose is the start of a chain of poses. Note that _the transform objects are not automatically updated to reflect changes in the composing poses_.

`calc_relative_pose(.)`