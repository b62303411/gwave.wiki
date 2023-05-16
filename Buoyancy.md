Water viscosity and surface tension play a key role in how objects interact with water, especially at the water's surface. When a boat is in water, it experiences a damping force due to the water's viscosity, which can be modelled as a drag force proportional to the velocity of the boat. This damping force can help to mitigate the bouncing behavior you're observing.

Here are a few possible ways to adjust your script to better simulate water viscosity:

Add a damping force to the Rigidbody: You can add a damping force to the rigidbody to simulate the effect of water viscosity. This can be done in the FixedUpdate method. The damping force can be calculated as a proportion of the velocity of the rigidbody, with the proportionality constant acting as the viscosity coefficient. For example:

Adjust the drag coefficient based on velocity: In real fluid dynamics, the drag coefficient isn't a constant—it varies with the speed of the object moving through the fluid. At very low speeds, the drag coefficient is higher (due to viscous forces), and it decreases as the speed increases, before increasing again at high speeds (due to compressibility effects). You could implement a similar effect by adjusting the drag coefficient based on the speed of the rigidbody. This might involve using a lookup table or a mathematical function to calculate the drag coefficient from the speed.

Add a buoyancy force: If you haven't already, you could add a buoyancy force to the rigidbody to simulate the upward force exerted by the water. This is typically done by calculating the volume of the object that's under the water and applying an upward force proportional to this volume. The proportionality constant is the density of the water multiplied by the acceleration due to gravity.

Use a physics material: Unity allows you to specify a physics material for a collider. This material can have properties such as friction and bounciness, which affect how the object interacts with other objects. For a boat in water, you would typically want a low bounciness to simulate the damping effect of the water.

## Techniques:
### 6 Box collider 
![image](https://github.com/b62303411/gwave/assets/17011078/02d61b99-a58a-46c3-a69a-8203f18ab921)
The box collider is used by the rigid body to calculate the center of mass.
### 1 Probe plane:
I create a plane that will be a mesh collider in order to simulate the same effect has the wave
![image](https://github.com/b62303411/gwave/assets/17011078/6dd008de-238d-4b46-9395-bbb882a931ce)
Use a simplified mesh for the collider: Instead of using the same mesh for the visual representation of the water and the physics calculations, you could use a simplified version of the mesh for the collider. This could have fewer vertices, making the physics calculations less expensive.
I'm also considering using a much simpler plane for the collision but then using some tessellation techniques to gain precision. I would like to avoid having to create a plane that follows each ship around and would rather have some form of Kd-tree generative plane for each floating body. Something to explore..

https://studio.youtube.com/video/xx8yDXpeiz8/edit

To calculate the buoyancy, a ray is cast upward from the center of each box collider.  The point that hits the mesh collider is used as a reference point of how much we are submerged, then a proportion of the box is calculated to approximate the volume being displaced, and from there a simple Archimed force is calculated, there we apply the force. 
