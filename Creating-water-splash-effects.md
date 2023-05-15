Creating water splash effects in Unity can be achieved in several ways, depending on the complexity and realism you want. Here are two approaches:

Approach 1: Using Unity's Particle System
The simplest way to create a water splash effect is using Unity's built-in Particle System.

Here's a basic setup you could use:

Create a new Particle System: Right-click in the Hierarchy, go to "Effects" and select "Particle System". This will be your water splash effect.

Customize the Particle System: You need to adjust the settings to make it look like a water splash. Here's an example of settings you might use:

Duration: 1
Looping: Unchecked
Start Lifetime: 1
Start Speed: 5
Start Size: 0.2
Start Color: Blue
Emission: Rate over Time 100
Shape: Cone, Angle: 0, Radius: 0.1
Renderer: Render Mode: Stretched Billboard, Length Scale: 0.5
Add a "Color over Lifetime" module and make the particles fade out over their lifetime
Attach the Particle System to your boat: You'll want to make the Particle System a child of your boat object in the hierarchy, and position it at the rear of the boat or wherever you want the splash to appear.

Control the Particle System with a script: You'll need a script that turns the Particle System on and off based on the boat's movement. Here's an example in C#:
`using UnityEngine;

public class Boat : MonoBehaviour
{
    public ParticleSystem waterSplash;
    public float speedThreshold = 0.1f;
    
    private Vector3 previousPosition;

    void Update()
    {
        Vector3 currentPosition = transform.position;
        float speed = (currentPosition - previousPosition).magnitude / Time.deltaTime;

        if (speed > speedThreshold && !waterSplash.isPlaying)
        {
            waterSplash.Play();
        }
        else if (speed <= speedThreshold && waterSplash.isPlaying)
        {
            waterSplash.Stop();
        }

        previousPosition = currentPosition;
    }
}
`