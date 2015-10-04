Ravelin uses _poses_ (an identical concept to a _frame_) that consist of translation and orientation in 2D or 3D. Poses (**Pose2**/**Pose3**) can be defined with respect to another pose using the `rpose` field of the object (which points to another pose using a `shared_ptr`); if the pose is defined with respect to the global frame, the pointer should be null.

If pose A is to be referenced by pose B, pose A should be initialized as a `shared_ptr`. 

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

Circular pose references (A relative to B relative to C relative to A) is not supported: the `shared_ptr` reference counting will not work properly (memory will not be freed)and the algorithm that computes transformations between poses will not terminate.

### Converting between poses

The running time necessary to convert quantities (for example, points, vectors, inertias) between poses will be proportional to the number of relative poses in a chain (imagine Pose A is defined relative to Pose B, which is defined relative to Pose C, etc.) Conversion is performed automatically (and lazily) using an algorithm that establishes a common link between the poses. The computationally expense can be mitigated in the following ways: 1) the user can keep from creating long chains of poses; 2) the user can break the chain using `update_relative_pose(.)` (see below); or 3) a Transform2/3 can be used to compute the transformation between two poses (see below) for repeated evaluations. 

### Updating relative poses
If one wants to update the relative pose of pose A _while retaining the absolute pose in the world_, the `update_relative_pose(.)` method should be used. The example below illustrates this:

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

    // P2->x is now equal to (1,0,0)

### Transform2 and Transform3

Transform objects allow the user to convert between two frames related through a long chain of poses using a single operation: if quantities are to be converted between the two poses repeatedly, a Transform2/3 object should be used in place of automatic (lazy) conversion. Note that _the transform objects are not automatically updated to reflect changes in the composing poses_.

A transform can be obtained from the `calc_relative_pose(.)` method:

    // initialize the poses
    shared_ptr<Pose3d> source(new Pose3d);
    shared_ptr<Pose3d> dest(new Pose3d);

    // set a chain of poses
    source->rpose = A;
    A->rpose = B;
    B->rpose = C;
    C->rpose = target;

    // populate the pose data here
    // ...

    // create the transform
    Transform3d destTsource = Pose3d::calc_relative_pose(source, dest);

    // transform the two points lazily - this is slow b/c the chain of poses must be traversed twice 
    Vector3d pt_source(1, 1, 0, source);
    Vector3d pt2_source(2, 3, 1, source);
    Vector3d pt_dest = Pose3d::transform_point(pt_source);
    Vector3d pt2_dest = Pose3d::transform_point(pt2_source);

    // transform the same two points - this is faster
    Vector3d pt_dest_ = destTsource.transform_point(pt_source);
    Vector3d pt2_dest_ = destTsource.transform_point(pt2_source);
