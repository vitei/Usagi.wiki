The original particle editor was the first tool created for Usagi; something was needed quickly and in time for a demo (the editor and original particle system were knocked up in only two weeks by one developer). The quickest way to get it up and running was determined to be IMGUI.  

![](images/particleed.png)

The executable is available at Tools/bin/ParticleEditor.exe, but it is probably wisest to build it as required.
It is currently in a fairly buggy state, but has been kept in working condition until its replacement is ready.
Most of the parameters should be self explanatory. It can only save and load from a set directory and you must build the game after copying over textures to ensure that the particle editor can load them.  


At the request of the artists everything was put onto a single page so they could see all the options at once (this means you need a monitor with a decent resolution to be able to use it).  


As so often happens a temporary tool became the corner stone of our development. A replacement tool using the ATF libraries is in an almost complete state. 

You can change your preview angle and distance by holding down **Alt** and using the mouse (mouse wheel to zoom, right mouse to pan, left mouse to rotate).   

You can test ribbon trails by moving the emitter with the gamepad sticks.  

There are two preview modes, Effect and Emitter which you can switch between freely.  

In the 0.3 branch the model loader is working again so you can compare effects against models for a sense of scale.  

## Effects

To view the effect being edited you must set the preview mode to effect in the preview window at the top left of the screen.

All of the effect parameters are on the left hand side
 - Preload: The number of instances to keep in memory so allocations aren't done per instance
 - Add Emitter: Adds a previously saved emitter
 - Add Trail: Adds a ribbon trail (these can currently only be added to effects, not emitters).  

For each emitter if you expand their parameters you can set their:
 - Position
 - Scale
 - Rotation
 - Particle Scale (a multiplier to the scales calculated by the effect)
 - Start Time (to delay the emitter being spawned)


## Emitters

All of the emitter parameters are on the right.  

To view the emitter being edited you must set the preview mode to emitter in the preview window in the top left of the screen.

### File

Load or save an emitter

### Shape settings

Here you can specify a shape for an emitter, The settings you have available depend on the type of shape you want to spawn in. For shapes other than point you can set the **hollowness** value so that particles are not spawned from the center. A hollowness value of 1 will cause particles to only be spawned from the surface of the shape.  

The **velocity** and **gravity** settings for the shape allow you to move it over time. For instance if you wanted an emitter that was launched upwards but pulled down to the ground by velocity, constantly giving off sparks over time you would set an upward velocity (Y is up in Usagi) and a downward gravity vector.

Setting **particle escape velocity** means that particles launched by this shape will be spawned with a velocity away from the center of the shape.  

### Emission

Emission controls the rate at which particles are spawned
 - Mode
   - Timed: The emitter exists for a set time
   - One shot: On spawning the emitter emits the maximum number of particles immediately and once only.
   - Infinite: **Use with care** The effect will continue until stopped in code
 - Max particles: In one shot the number of particles to emit, in other modes the maximum number of living particles to allow (regardless of other spawn options)
 - Interval: The time between turning on and off.
 - Release Random: A random value applied to the length of time the emission is disabled
  - Effect Duration: The length of time before the emitter is destroyed automatically in Timed mode
  - Emission Rate: The number of particles emitted per second (the left value is the lifetime, the right is the rate of emission, you can add more keys to adjust the emission rate over lifetime)

### Blend

Controls the blending mode used by the particles.
The last value, **Softness range** controls fade out of soft particles.

### Sorting

Controls the layer and the priority. Lower priority emitters in the same layer are drawn first.
Depth offset


### Texture

By using repeat x, y in the texture parameter section you can use textures with multiple frames. The timing of which is specified with the Anim timing drop down. 

### Color, alpha and scaling   

Color alpha and scale are updated on the GPU and so are controlled by passing in 3 values for each along with timings indicating at what fraction of a particles life to begin transitioning from one to the next.  

The starting scale of particles is controlled by the **Base scale value** and **randomise**


