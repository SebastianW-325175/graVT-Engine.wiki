Utility class used internally to calculate a body's moment of inertia based on it's collider shapes. I uses the following formulas to calculate the value:
###### CircleCollider2D
$$\text{MomentOfInertia} = \frac{\text{mass} \cdot (\text{radius} \cdot \text{scale})^2}{2},$$

where:

$\text{mass:}$ the mass, in kg, of the body, input by the user;

$\text{radius:}$  radius of the CircleCollider2D;

$\text{scale:}$ local scale of the component, expressed by it's `transform.lossyScale.x` property.

###### BoxCollider2D
$$\text{MomentOfInertia} = \frac{\text{mass} \cdot ((\text{size}_y \cdot \text{scale}_y)^2 + (\text{size}_x \cdot \text{scale}_x)^2)}{12},$$

where:


$\text{mass:}$ the mass, in kg, of the body, input by the user;

$\text{size:}$ two-dimensional vector comprised of the box's width and height, expressed by it's `size` property;

$\text{scale:}$ two-dimensional vector comprised of the local scale of the component, expressed by it's `transform.lossyScale` property.