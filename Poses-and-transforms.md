Ravelin considers _poses_ (an identical concept to a _frame_) that consist of translation and orientation in 2D or 3D. Poses (**Pose2** x/**Pose3** x) can be defined with respect to another pose using the `rpose` field of the pose (which points to another pose using a `shared_ptr`); if the pose is defined with respect to the global frame, the pointer should be null.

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

### Updating relative poses
If one wants to update the relative pose of pose A _while retaining the overall pose in the world_, the `update_relative_pose(.)` method should be used. The example below illustrates this:

    // create two poses
    shared_ptr<Pose3d> P1(new Pose3d);
    shared_ptr<Pose3d> P2(new Pose3d);

    // setup translations
    P1->x = Origin3d(1, 0, 0);
    P2->x = Origin3d(0, 0, 0);

    // setup pose 2 to refer to pose 1
    P2->rpose = P1;

    // change pose 2 to refer to the global frame
    P2->update_relative_pose(GLOBAL);

    // P2->x is equal to (1,0,0)

### Transform2 and Transform3

Transform objects provide a fast transformation between two poses. These objects are particularly useful (yielding computational efficiency) if the source and/or target pose is the start of a chain of poses. Note that _the transform objects are not automatically updated to reflect changes in the composing poses_.

A transform can be obtained from the `calc_relative_pose(.)` method:

    // initialize the poses
    shared_ptr<Pose3d> source(new Pose3d);
    shared_ptr<Pose3d> dest(new Pose3d);

    // populate the pose data here
    // ...

    // create the transform
    Transform3d destTsource = Pose3d::calc_relative_pose(source, dest);

    // transform a point to see how it works
    Vector3d pt_source(1, 1, 0, source);
    Vector3d pt_dest = destTsource.transform_point(pt_source);
