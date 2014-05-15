"Spatial quantities" includes all necessary quantities used in 3D rigid body kinematics and dynamics computations and includes spatial velocity, acceleration, forces, momentum, and inertia. Velocity, acceleration, forces, and momentum are vectors (six-dimensional vectors) while inertia is densely represented as a 6x6 matrix (with a sparse representation depending on the inertia type). 

Each spatial quantity must be defined with respect to a particular frame (even if that frame is the ``global'' or absolute frame): each of the data structures discussed below has a field, `pose` that determines the pose that the quantity is defined within.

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
Spatial velocities and accelerations are defined using the convention in Featherstone's 1987 book (Robot Dynamics Algorithms), with the top three components of the vector representing the angular velocity/acceleration and the bottom three components representing the linear velocity/acceleration.

    // example: shows setting up a angular velocity of [ 0 1 0 ] and linear velocity of [ 2 2 2 ] for a
    // rigid body
    // 1. create the pose object
    shared_ptr<Pose3d> P(new Pose3d);

    // 2. we'll have this pose represent the position and orientation of the rigid body's inertial frame
    // ... (init the position and orientation here)

    // 3. setup the velocity
    // note that the linear and angular velocity vectors must be defined in the proper frame as well
    SVelocityd v(P);
    P.set_linear(Vector3d(2,2,2,P));
    P.set_angular(Vector3d(0,1,0,P));

### Spatial forces and momenta
Spatial forces and momenta are defined using the convention in Featherstone's 1987 book (Robot Dynamics Algorithms), with the top three components of the vector representing the force/linear momentum components and the bottom three components representing the torque/angular momentum components.

### Spatial rigid body inertias 
The `SpatialRBInertia`x class represents the core properties of rigid body dynamics inertia- mass, center-of-mass, and moment of inertia (MoI) matrix using a relatively sparse representation (only 10 floating point values are necessary because the MoI matrix is symmetric; Ravelin stores the full matrix and thus consumes 13 floating point values). The key values are: `m`, the mass of the rigid body; `J`, the MoI matrix; and `h` the vector from the origin of the reference frame to the center of mass. These values give rise to the following 6x6 matrix:

    | -hx*m         I*m  |
    | J - hx*hx*m   hx*m |

where `hx` is the skew symmetric matrix determined by the tensor form of `h` and `I` is the 3x3 identity matrix.

### Spatial articulated body inertias
Spatial "articulated body inertias" come from the O(n) recursive algorithms of Featherstone and others that treat an articulated body as a handle and ***fill this in***. Such matrices have the form:

    | H' M |
    | J  H |

where H, J, and M are 3x3 matrices. The spatial articulated body inertia class does not construct or use the 6x6 matrix (unless specifically asked to by the user). All arithmetic and inversion is performed using the sparse representations of the matrix.

