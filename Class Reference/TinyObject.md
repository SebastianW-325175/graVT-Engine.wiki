TinyObject is meant to simulate the smallest types of objects in your game. What "smallest" means exactly is purposefully vague, but it can be interpreted as massive objects that are subject to gravitational forces of much larger bodies and do not have a gravitational field themselves. Their position is integrated automatically every physics frame.
Position and rotation is integrated using Euler's method.
## Setup
#### Object Structure
To create a new TinyObject in your game, first you're going to need a World2D in which the object can move around. You can attach `TinyObject.cs` as a component to any type of object, as long as it has a Transform property and is a child of a World2D instance. Make sure to give it a Collider2D as well, otherwise it won't work - any two-dimensional collider will work.
#### Configuration
At this point, you should have the right object structure in place, but before you press play, you need to configure the object's properties.

| Property          | Description                                                                                                                                                                                                                                                                                                                                                                                                    |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mass*             | The mass of the simulated body, in kilograms. 1kg is approximately 2.2lbs.                                                                                                                                                                                                                                                                                                                                     |
| World2D           | This is a reference to the parent World2D. You do not need to set this manually, as any World2D objects in your project will look through their children on startup and mark their physics objects automatically.                                                                                                                                                                                              |
| Collider          | This is a reference to the collider that the body should use as it's physical shape. Will be set to the first Collider2D component found on the object automatically on startup, but if your object uses more colliders, you can choose to set it manually. In that case, your assigned collider will used as the physical shape of the body.                                                                  |
| Moment of Inertia | Every physical body has a moment of inertia, which is a measure of how hard it resists rotational acceleration. It can be though of as the rotational analogue to mass. You do not need to set this property manually, because it will be calculated based on the body's collision shape automatically on startup. You may choose to set it manually though, in which case the input number will be respected. |

Required*
## Methods
#### void ApplyForce(Vector2 force)
Applies a physical force to the object at it's center of mass, for one physics tick. The force is measured in Newtons. If you need to apply a constant force on an object, you should call this method every physics tick for as long as you need.
#### void ApplyForce(Vector2 force, Vector2 offset)
Works like [void ApplyForce(Vector2 force)](#void-applyforcevector2-force), but applies the force at the point offset from the body's center of mass by the given Vector2 offset. The offset is defined in local space coordinates.
#### void ApplyTorque(float torque)
Applies a torque to the body, given in Newton-meters.
#### Bounds2D GetBounds()
Gets the Bounds2D object, which is the smallest AABB containing the body's collider.