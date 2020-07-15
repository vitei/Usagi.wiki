The PostFX library is for all code relating to post process effects. Given the focus on 3DS this library is not overly fleshed out.  

## PostFXSys  

This is the main class for handling post process effects. It is currently necessary to use it rather than setting up effects individually. It creates the render targets necessary for the requested effects, and also updates source and destination render targets for effects as they are enabled and disbled. It is also responsible for handling resizing of render targets.  

Currently the system must be initialized by the game

```cpp
void PostFXSys::Init(GFXDevice* pDevice, uint32 uWidth, uint32 uHeight, uint32 uEffectFlags);
```

Where effect flags is a bit field specifying the effects you want your game to support (not necessarily be enabled all of the time).
 - EFFECT_FXAA - [Fast approximate anti-aliasing](https://en.wikipedia.org/wiki/Fast_approximate_anti-aliasing)
 - EFFECT_BLOOM - [Bloom](https://en.wikipedia.org/wiki/Bloom_(shader_effect)) - Will cause the system to generate HDR targets
 - EFFECT_DEFERRED_SHADING - [Deferred Shading](https://en.wikipedia.org/wiki/Deferred_shading)
 - EFFECT_SKY_FOG - A skysphere using a cube map which blends in with the geometry based on distance
 - EFFECT_SMAA - [Enhanced Subpixel Morphological Antialiasing](http://www.iryoku.com/smaa/)
 - EFFECT_SSAO - [Adaptive Screen Space Ambient Occlusion](https://software.intel.com/content/www/us/en/develop/articles/adaptive-screen-space-ambient-occlusion.html)

Motion blur was broken when making changes to the graphics library and is not currently available  
Note that you may have to alter the default values for SSAO at this time to get it to work (they are calibrated to a rather large scene scale)  

The effects you pass in will be enabled by default, but you can change which effects are enabled at run time with:  

```cpp
void PostFXSys::EnableEffects(GFXDevice* pDevice, uint32 uEffectFlags);
```

Note that you can only pass in flags which you specified when creating the PostFXSys.  


## Adding new effects

All post process effects inherit from the PostEffect base class, which in its self is a RenderNode (automatically drawn and ordered by the Scene).  

In the constructor you should call RenderNodes functions SetLayer and SetPriority to control when then effect is drawn.