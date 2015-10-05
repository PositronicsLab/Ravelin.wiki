### Rigid bodies

### Articulated bodies
- made up of joints and links (rigid bodies)
- will encapsulate articulated bodies def'd in absolute coordinates at a point in the future (for convenience)
- reduced coordinates

#### Implicit and explicit joint constraints
Constraints for explicit joints never need to be considered directly; they are explicitly accounted for in the coordinates of an articulated body defined using independent coordinates. Implicit joint constraints are defined using equations that take the form **C(q) = 0**, where **q** is the independent coordinates of a rigid or multi-rigid body. 

#### Joint types
- Fixed: a joint that "welds" two rigid bodies together (highly efficient for articulated bodies defined in independent coordinates, highly inefficient when the joint is used for implicit constraints 
- Revolute: a joint that admits a single rotational degree of freedom
- Spherical: a true spherical joint, meaning that the joint can suffer from gimbal lock, where two axes become aligned and a rotational degree of freedom is lost 
- Universal: a joint that admits two degrees of freedom along two orthogonal rotational axes
- Prismatic: a joint that admits one translational degree of freedom along an axis

### Dynamic bodies
- every articulated body is a dynamic body
- every rigid body is a dynamic body
- super bodies