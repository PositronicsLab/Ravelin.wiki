### Euler and spatial representations for rigid body orientation

The minimal representation for orientation (Euler angles, roll-pitch-yaw, Tait-Bryan angles, etc.) of a rigid body in 3D admits singularities. Ravelin uses _Euler parameters_ (also known as "unit quaternions") for rigid body orientation, which are non-minimal, but computationally efficient and do not admit singularities. This issue is also relevant to to articulated bodies defined in minimal coordinates _with floating bases_.

### Frame for generalized quantities

All generalized quantities are defined in a body's mixed pose (also known as it's gc [generalized coordinate] pose). This frame is:
- _for a rigid body_: collocated with the rigid body's pose, but aligned with the global frame
- _for an articulated body defined in minimal coordinates_: collocated with the pose of the base link, but aligned with the global frame

### Generalized coordinates

For individual rigid bodies (i.e., rigid bodies not links in an articulated body) in 3D, the number of generalized coordinates will be composed of seven values: three for the position of the center of mass (the first three components of the generalized coordinate vector) and four for the Euler parameters (the last four components of the vector):

    // outputs the position and axis-angle orientation of a rigid body
    void output_coords(boost::shared_ptr<Ravelin::RigidBodyd> body)
    {
      Ravelin::VectorNd gc;
      body->get_generalized_coordinates_euler(gc);
      std::cout << "position: " << gc[0] << " " << gc[1] << " " << gc[2] << std::endl;
      std::cout << "orientation: " << AAngled(Quatd(qc[3], qc[4], qc[5], gc[6])) << std::endl;
    } 

For articulated bodies defined in minimal coordinates (`RCArticulatedBodyf` and `RCArticulatedBodyd`), we consider two cases:
- for fixed bases (i.e., the multi-rigid body is affixed to the environment), the number of coordinates is equivalent to number of joint degrees of freedom 
- for floating bases, the number of coordinates is equivalent to the number of joint degrees of freedom, plus three for the floating base position, plus four for the floating base Euler parameters. 

The code below illustrates these two cases:

    void output_coords(boost::shared_ptr<Ravelin::RCArticulatedBodyd> body)
    {
      // get the generalized coordinates
      Ravelin::VectorNd gc;
      body->get_generalized_coordinates_euler(gc);

      // output it
      if (body->is_floating_base())
        std::cout << "joint position: " << gc << std::endl;
      else 
      {
        const unsigned j = body->num_joint_dof_explicit());
        Ravelin::SharedVectorNd q = gc.segment(0, j);
        Ravelin::SharedVectorNd x = gc.segment(j, j+3);
        Ravelin::Quatd quat(gc[j+3], gc[j+4], gc[j+5], gc[j+6]);
        std::cout << "joint positions: " << q << std::endl;
        std::cout << "floating base position: " << x << std::endl;
        std::cout << "floating base orientation: " << Ravelin::AAngled(quat) << std::endl;
      }
    }

#### How to find a component of the generalized velocity/force/acceleration vector that corresponds to a joint degree of freedom

You can get the **starting index** (a joint may have more than one degree of freedom) into the generalized velocity/force/acceleration vector that corresponds to the desired joint by calling `Joint::get_index(.)`. 

`RCArticulatedBodyd`/`RCArticulatedBodyf` _reserves the right to reorder the vectors of links and joints,_
 so you should not rely upon the ordering of joints passed in to `RCArticulatedBodyd`/`RCArticulatedBodyf` to indicate the components of the generalized coordinates. 

### Generalized accelerations
**For rigid bodies**, generalized accelerations are equivalent to _spatial_ accelerations: three components will correspond to linear acceleration and three components will correspond to angular accelerations. **For articulated bodies** defined in minimal coordinates (`RCArticulatedBodyf` and `RCArticulatedBodyd`) _with a floating base_ and possessing `j` joint degrees of freedom, the first `j` components of the generalized acceleration vector will correspond to the joint accelerations. The next three components will correspond to the linear acceleration, and the final three components will correspond to the angular acceleration:

    void output_accel(boost::shared_ptr<Ravelin::RCArticulatedBodyd> body)
    {
      // get the generalized acceleration
      Ravelin::VectorNd ga;
      body->get_generalized_acceleration(ga);

      // output it
      if (body->is_floating_base())
        std::cout << "joint acceleration: " << ga << std::endl;
      else 
      {
        const unsigned j = body->num_joint_dof_explicit());
        Ravelin::SharedVectorNd qdd = ga.segment(0, j);
        Ravelin::SharedVectorNd xdd = ga.segment(j, j+3);
        Ravelin::SharedVectorNd alpha = ga.segment(j+3, j+6);
        std::cout << "joint acceleration: " << qdd << std::endl;
        std::cout << "floating base linear acceleration: " << xdd << std::endl;
        std::cout << "floating base angular acceleration: " << alpha << std::endl;
      }
    }

### Generalized velocities
Rigid body angular velocity components for rigid bodies and articulated bodies (defined in independent coordinates) can be represented using a three dimensional representation or using the time derivative of Euler parameters. The generalized velocity functions allow converting between these representations, as the code fragment below shows:

    // integrate generalized coordinates forward
    void integrate_position(boost::shared_ptr<Ravelin::DynamicBodyd> db, double dt)
    {
      Ravelin::VectorNd gc, gv;
      db->get_generalized_coordinates_euler(gc);
      db->get_generalized_velocity(Ravelin::DynamicBodyd::eEuler, gv);
      gv *= dt;
      gc += gv;
      db->set_generalized_coordinates_euler(gc);
    }

    // integrate generalized velocity forward
    void integrate_velocity(boost::shared_ptr<Ravelin::DynamicBodyd> db, double dt)
    {
      Ravelin::VectorNd gv, ga;
      db->get_generalized_velocity(Ravelin::DynamicBodyd::eSpatial, gv);
      db->get_generalized_acceleration(ga);
      ga *= dt;
      gv += ga;
      db->set_generalized_velocity(Ravelin::DynamicBodyd::eSpatial, gv);
    }


### Generalized inertias
Generalized inertias are symmetric and positive definite (unless a mass is erroneously zero or negative or the rigid body inertia matrix is not symmetric, positive definite).  

For a rigid body, the generalized inertia will look like:

    m*I    -hx*m
    hx*m   J - m*hx*hx

where `I` is the 3x3 identity matrix, `m` is the mass, `J` is the inertia matrix, and `hx` is a skew symmetric tensor computed using the vector from the center of mass to the reference point on the rigid body. Let us call this matrix `M`.

For articulated bodies, the generalized inertia matrix will take the form:

    H   K
    K'  M

where `M` is defined above, `K` is another matrix (best described by Featherstone, 1987), and `H` is known as the "joint space inertia matrix".


### Generalized forces
Generalized forces comprise all forces acting on the "system" and will include gravitational forces, contact forces, and any other "externally" applied forces as well as inertial forces and Coriolis forces. For a single rigid body, the first three components of the generalized force vector will correspond to a force; the last three components will correspond to a torque:

    void output_force(boost::shared_ptr<Ravelin::RigidBodyd> rb)
    {
      Ravelin::VectorNd f;
      rb->get_generalized_force(f);
      std::cout << "force acting on the rigid body: " << f[0] << " " << f[1] << " " << f[2] << std::endl;
      std::cout << "torque acting on the rigid body: " << f[3] << " " << f[4] << " " << f[5] << std::endl;
    }

For an articulated body with `j` degrees-of-freedom admitted by the joint constraints, the first `j` components of the generalized force vector correspond to Coriolis forces, gravitational forces, actuator forces, etc. For articulated bodies with floating bases only, the next three components correspond to the forces acting on the floating base and the final three components correspond to the torques acting on the floating base.

### Putting it together: example of Euler integration

    // integrates a dynamic body, whether rigid or multi-rigid, forward
    // the only external force acting on the body is gravitational force acting along the y axis
    void integrate_euler(boost::shared_ptr<Ravelin::DynamicBodyd> body, double dt)
    {
      const double G = 9.8;  // acceleration due to gravity
      Ravelin::VectorNd gc, gv, gve, ga;

      // clear all forces on the body 
      body->reset_accumulators();

      // attempt to get the body as an articulated body
      boost::shared_ptr<Ravelin::ArticulatedBodyd> ab = boost::dynamic_pointer_cast<Ravelin::ArticulatedBodyd>(body);
      if (ab)
      {
        // add gravitational forces to each link
        for (unsigned i=0; i< ab->get_links().size(); i++)
        {
          boost::shared_ptr<Ravelin::RigidBodyd> link = ab->get_links()[i];
          const double mg = G*link->get_inertia().m;

          // the force is applied at the center of mass and along the y-axis,
          // so we use the mixed pose for this (the mixed pose is defined at the
          // center of mass of the link and is aligned with the global frame)
          Ravelin::SForced f(0.0, -mg, 0.0, 0.0, 0.0, 0.0, link->get_mixed_pose());

          // add the force
          link->add_force(f);
        }
      }
      else
      {
        boost::shared_ptr<Ravelin::RigidBodyd> rb = boost::dynamic_pointer_cast<Ravelin::RigidBodyd>(body);
        assert(rb);

        // setup gravitational force 
        const double mg = G*rb->get_inertia().m;

        // the force is applied at the center of mass and along the y-axis,
        // so we use the mixed pose for this (the mixed pose is defined at the
        // center of mass of the body and is aligned with the global frame)
        Ravelin::SForced f(0.0, -mg, 0.0, 0.0, 0.0, 0.0, rb->get_mixed_pose());
        rb->add_force(f);
      }

      // compute forward dynamics (calculate accelerations)
      body->calc_fwd_dyn();

      // get the current velocity using Euler parameters (if relevant)
      body->get_generalized_velocity(Ravelin::DynamicBodyd::eEuler, gve);

      // integrate the generalized velocity (using spatial parameters) forward
      body->get_generalized_acceleration(ga);
      body->get_generalized_velocity(Ravelin::DynamicBodyd::eSpatial, gv);
      ga *= dt;
      gv += ga;

      // integrate the generalized position forward
      body->get_generalized_coordinates_euler(gc);
      gve *= dt;
      gc += gve;
      body->set_generalized_coordinates_euler(gc);

      // *now* set the generalized velocity- velocity may be defined using 
      // the body coordinates, so we want to set it last
      body->set_generalized_velocity(Ravelin::DynamicBodyd::eSpatial, gv);
    }

### Jacobian matrices

Jacobians convert velocities (and forces) from one set of coordinates to another. For example, Jacobians transform generalized velocities of a multi-rigid body to spatial velocities at a link. `DynamicBodyd` and `DynamicBodyf` objects all provide a method to compute Jacobians. The example below shows how to compute a velocity at a link in order to perform inverse kinematics with resolved motion rate control:

The `calc_jacobian(.)` function requires two poses, the `source` pose and the `target` pose. `source` should match the pose of the "input" velocity (`v` in `xdot=J*v`) or the pose of the "output" force  (`F` in `F=transpose(J)*f)`, where `J` is the Jacobian matrix. `target` should match the pose of the "output" velocity (`xdot` in `xdot=J*v`) or the pose of the "input" force (`f` in `F=transpose(J)*f`). _If the `source` or `target` poses are not set correctly, the Jacobian matrix will not yield the expected transformations._ The frame consistency checks in the rest of the Ravelin library help the user avoid such problems.

    // performs a single iteration of Resolved Motion Rate Control
    void calcIK_RMRC(boost::shared_ptr<RCArticulatedBodyd> body, const SVelocityd& dx, boost::shared_ptr<RigidBodyd> end_eff, Ravelin::VectorNd& q)
    {
      const boost::shared_ptr<const Ravelin::Pose3d> GLOBAL_3D;
      const unsigned SPATIAL_D = 6;

      // compute the Jacobian at the current configuration. We'll use the GLOBAL_3D frame 
      // for the source pose below arbitrarily (since the base is fixed). The target pose
      // should be in the same frame as the operational space differential.
      assert(!body->is_floating_base()); 
      Ravelin::MatrixNd J;
      body->calc_jacobian(GLOBAL_3D, dx.pose, end_eff, J);

      // need to convert dx, with angular velocity on top, to linear velocity on top
      q.resize(SPATIAL_D);
      q[0] = dx[3];  q[1] = dx[4];  q[2] = dx[5];
      q[3] = dx[0];  q[4] = dx[1];  q[5] = dx[2];

      // solve J*q = dx  (for simplicity of this example, we assume that J is square)
      Ravelin::LinAlgd LA;
      LA.solve_fast(J, q);
    }