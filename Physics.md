xygine provides the option to use Box2D for collision detection and physics simulation. By default Box2D is not invoked by xygine unless an instance of `xy::Physics::World` exists. The best place to create this is in the same scope as `xy::Scene` as physics components in the scene graph rely on the existence of the physics world. The physics world class has a few options, including the ability to set the gravity (which defaults to that approximately of Earth's), setting the pixel scale - that is the number of SFML pixels mapped per metre in the physics world, as well as inheriting from `sf::Drawable`. The latter is useful because it means you can directly draw physics debug output as easily as any other SFML drawable object:

    renderTarget.draw(physicsWorld);

The physics world class requires a valid message bus object on construction, which allows physics events to be broadcast via messages. These messages can then be interpreted by any part of xygine. (TODO expand on this when custom callback functions are implemented).
    Once a physics world has been created entities may then have a `RigidBody` component attached to them. Each entity may only have one body attached, and once attached the transform of the entity can no longer be updated manually. Entity positions, therefore, should first be set if they need to be spawned in a particular location, before attaching the `RigidBody` component. The component will then be initialised at this position. `RigidBody` components can be any of the three types of components offered by Box2D - Static, Dynamic or Kinematic. As xygine relies entirely on Box2D for its default physics the [Box2D documentation](http://box2d.org/manual.pdf) can offer valuable insight to the design and use of xygine's physics system, and details the types of available rigid bodies. The `RigidBody` component can be created via the appropriate factory function:

    auto rigidBody = xy::Physics::RigidBody::create(messageBus, xy::Physics::RigidBody::Type::Dynamic);

Once the body is created it is ready to be configured. `RigidBody` objects on their own do not interact with the world, they require `CollisionShape` objects attached to them to define their shape, density and mass, and can optionally have `Joint` objects attached to them, to join them to other `RigidBody` components. Currently xygine offers:

######CollisionEdgeShape
######CollisionRectangleShape
######CollisionPolygonShape
######CollisionCircleShape

Collision shapes can be created on the stack, configured, then added to a `RigidBody` component. The shapes are copied into the component, so can be reconfigured and attached to multiple components. Letting the shape go out of scope will not affect any of the bodies to which they are attached. `RigidBody::addComponent<T>()` returns a pointer to the newly created collision shape attached to the component, so settings of a particular instance can be updated. Just be aware that once a body is destroyed as are any shapes attached to it, so pointers to these will become invalid. Using the messaging system is it possible to recieve destruction notifications and nullify pointers when necessary.