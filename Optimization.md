A lot of this information comes from the experience of developing and releasing On Your Hands which is made in the Unreal Engine. Some of this information is for general knowledge but mostly *only* applies to Unreal Engine (5.0+)
## Some notes
* Given Unreal Engine is a very capable and heavy engine, optimization is a must even when creating a small scale or low poly game.
* Generally, you will experience a GPU bottleneck before any other kind and it is easily to detect with standard means (Task Manager, Frame rate drops etc.)
* Despite this though, when *diagnosing* a performance bottleneck in engine you need to consider the engine's own performance overheard that adds to your game's own performance.
* For the most accurate assessment of performance you want to package and run the locally installed executable for the game.
* Image upscaling or frame enhancement technology like AMD's FSR Or Nvidia's DLSS is **NOT** a replacement for optimization, even if your game includes this technology it should not be a solution for bad performance it should be an additional feature.
* Certain units of measurements and terminology will be often used and it is important that they are understood. 
    * Frame time - A more precise measurement of a game's "speed" or performance. The lower the number, the faster the game is running. For example, a game will either be running at 60fps or 30fps. A single frame in a 60fps game will occur every 16.6ms. A single frame in a 30 fps game will occur every 33.3ms. (Double that of a 60fps frame, just like 30 is half of 60)
    * Bottleneck - When a game's performance is limited by a certain computer component, acting as the weakest link. Just like the neck of a bottle slows down the flow of water, the slowest component will slow down the performance of the game.
    * VRAM - Similar to dedicated memory/RAM, VRAM is the memory specifically allocated to your GPU. Typically you will have less VRAM than standard RAM, rendering it a valuable resource to preserve along with the fact that exceeding the allocated amount of VRAM will eat into the system memory as it attempts to compensate. When VRAM is expended and things began being stored into the shared memory, there will be an EXTREME performance hit. Prevent this from happening as much as possible. Unreal will warn you once it happens on its own.
***
## General First Steps For Diagnosing Performance
### Commands
Unreal Engine has very useful commands for finding performance issues. The majority are under the `stat` command tree. 
Invoke the console with ` key and use one or a combination of these commands:
* `stat fps` - Shows a general fps counter with frame times in the top right corner *Additional note: Frame times only appear in engine or in a development/debug version of your game.* This can also be toggled on simply by selecting the `Show FPS` toggle in the viewport options window.  
* `stat unit` - Shows a list of a couple very important stats in the top right

    * `Frame` is the the amount of time a current frame lasts (Equivalent to frame time number in the fps command) 
    * `Game` is the time it takes for the game code to run (CPU bound)
    * `Draw` is the amount of time the *CPU* takes to do any rendering tasks in this frame.
    * `GPU` is the amount of time the GPU took to do it's rendering tasks in this frame.
    * `RHIT` is the time the rendering interface (DirectX/Vulkan/OpenGL) takes to render, this should usually be close but slightly higher than your GPU time. If it is significantly higher than GPU, focus on reducing this number first.
    * `DynRes` simply displays whether Dynamic Resolution is supported and if it is, what the current resolution is scaled to.
    * `Draws` reads out the amount of things that the renderer is currently drawing out, this can be stuff offscreen as well when applicable.
    * `Prims` is the number of triangles being drawn.

* `stat unitmax` - Same as unit but also shows the maximum value of the units on the right. *Also includes measurements for Memory and VirtualMemory.*
* `stat unitgraph / stat unittime` - Same as stat unit but additionally displays a graph for these values in the bottom left.
* `stat gpu`- Shows a lot of stats related to what is taxing the GPU, extremely useful when GPU bottlenecked. *Remember: anything related to `Slate` or `SlateUI` is related to the engine's interface, these values do not exist in an actual development packaged build and this command will overall be more accurate outside of the editor.*
* `stat drawcount` - Shows detailed information of all the things the engine is drawing on screen. Most of the information will also appear on the `gpu` graph but still useful nonetheless.
* `stat hitches` - Shows a scrolling number on the right side of the viewport of how long a lagspike or hitch was when they happen. The number is color coded based on the intensity (length) of the hitch.
***
## Solutions
### The Easy
If your project does not utilize certain features you can turn them off entirely, giving you a practically free boost to performance. Common things we disabled in our projects included things like:
* [Ambient Occlusion](https://docs.unrealengine.com/5.0/en-US/distance-field-ambient-occlusion-in-unreal-engine/)
* [Ray Tracing](https://docs.unrealengine.com/5.0/en-US/hardware-ray-tracing-in-unreal-engine/)
* [Anti-Aliasing](https://docs.unrealengine.com/5.1/en-US/anti-aliasing-and-upscaling-in-unreal-engine/)
* [Dynamic Resolution](https://docs.unrealengine.com/5.1/en-US/dynamic-resolution-in-unreal-engine/) (While this is a performance improving feature, we chose not to enable it because dynamic resolution does not play well with low-poly games.)

Utilizing the [Distance Culling Volume](https://docs.unrealengine.com/4.27/en-US/RenderingAndGraphics/VisibilityCulling/CullDistanceVolume/) or something similar to the [Culling Volumes](https://github.com/Skeleton-Studios/On-Your-Hands/tree/858071fde0b844adccff5c3d93fa998cceb84e31/Content/Objects/Optimization) can be a quick way to fix up cluttering of objects or help prevent unnecessary lights or shadows being rendered until they are needed. *Despite Unreal Engine using View Frustum culling, lights will very often continue being rendered when occluded or not in the camera's view, lowering performance. The Render Culling Volume specifically allows you to cull any nefarious lights that shouldn't be rendered at your discretion.* 

You can also manually adjust when a light culls using the `Max Draw Distance` setting. The higher the number, the farther away the light will stop rendering. The `Max Distance Fade Range` value will made the light start to fade out at a certain distance instead of just disappearing. 

When creating materials we also typically remove the [Specular](https://docs.unrealengine.com/4.27/en-US/Resources/ContentExamples/MaterialNodes/1_3/) on the material since we usually don't utilize reflections in our games.

### [LODs](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/LODs)
Due to the large amount of info written on LODs, I stored the information into a [subpage](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/LODs). 
***
### Real World Example [Project Zimbabwe Prototype & Project]
A lot of the previous documentation was written post-mortem of me working on optimizing On Your Hands but this writing is being done during the development of Project Zimbabwe and my discoveries. Before I looked at the main project I explored the game jam prototype to create a base I could bounce off of. The very first thing I did was look at some of the project settings and made a couple adjustments. 
![image](https://github.com/user-attachments/assets/ee3df168-1a58-43f5-82fa-f267ab5faef2)

First off, Reflections. This is what they were set to by default. I know that we aren't going to be using any complicated reflections in our project so I set reflections to *None* and *Reflection Capture Resolution* to 0.
Next, I went over some simple settings like disabling Motion Blur, Anti Aliasing, and TAA. I also disabled [Lumen](https://dev.epicgames.com/documentation/en-us/unreal-engine/lumen-global-illumination-and-reflections-in-unreal-engine) which is Unreal's advanced lighting solution utilizing Global Illumination. After that I went to the next major step which was packaging a Development version of the prototype to benchmark and diagnose performance.

![image](https://github.com/user-attachments/assets/e6622ba2-3f2c-47e7-88e2-76cf93fb3090)

While running the packaged game I do some profiling with the previously mentioned `stat` commands. The framerate seems fine but the first thing I noticed on the GPU profiler is some entries for "ScreenSpace AO" which is fine I can disable this with a cvar, but there is also an entry for "LumenSceneLighting" and "LumenScreenProbeGather" while sightjacking specifically. 

![image](https://github.com/user-attachments/assets/392b2f8d-20aa-4e25-961b-f077843552ff)

This is quite odd considering I disabled Lumen lighting in the project settings. This was quite challenging to understand but after a couple lucky google searches I found a cvar that would solve this issue: `r.LumenDiffuseIndirect.Allow=0` What this does is completely force anything related to Lumen to be disabled. To elaborate, this cvar would be placed into the DefaultEngine.ini for your project under the [Script/Engine.RendererSettings] section. These changes improved framerates measurably **without** making any visual changes to the game at all. All the changes I made to this project can be seen here:
![image](https://github.com/user-attachments/assets/96ddf158-b4fe-4e1e-9f67-2be51fcfb1dc)

There was one glaring issue that remained. Being that when you eyeshift the framerate effectively halved, this is because the game was still rendering the player camera while you are watching the enemy's vision. This problem was worsened because when the player is sightjacking an enemy they are still also in the eyeshifting "preview" mode. Meaning when the enemy's walk cycle comes back to where they were initially eyeshifting, the game will be rendering the scene **three** times!
I didn't want to really tackle this just yet because this was just a prototype and I knew sightjacking was going to be reworked in the main project. 

Looking at the new project, the problem did persist in a different way. The way eyeshifting now works was you would scroll through frequencies like a radio and each enemy's view would be on a certain frequency that you would dial to. When viewing an enemy their camera would get set to a render target and be viewed on the screen. The problem was that once the player finished eyeshifting the render target was still being previewed on the last enemy's camera offscreen, halving the framerate. So the way I fixed this was clearing the render target the moment the player stopped eyeshifting with this code:
![image](https://github.com/user-attachments/assets/5b904463-f377-470d-9d59-6fcfc176842c)
 This solved the problem but introduced a new one. Now when the player begins eyeshifting again, the camera view would be frozen until they re-dial into the correct frequency. I solved this by just telling the player class to process a scroll input when they begin eyeshifting to immediately refresh the last viewed frequency. 

The next step after fixing the first issue with eyeshifting was to improve performance on the player's end. When eyeshifting you lose complete control of the player and cannot move or interact with anything as them so it would be safe to disable the player camera to improve framerates while eyeshifting. Unfortunately there is one pretty major roadblock, being that for whatever reason, unreal refuses to let you disable the player camera. Even if you force the camera to be destroyed there will be a backup on that is rendered. This was a tricky situation because it meant either I would need to physically move the player's camera to the eyeshifted enemy or I would need to get a bit creative. Since I would rather die than try to rewrite how eyeshifting works I decided to get creative. Unreal has an option for you to constrain a camera's aspect ratio. 

![Screenshot_20241030_141455](https://github.com/user-attachments/assets/d69c5be7-5715-45a5-a29a-ede01cfb1ddc)
This allows the developer to specify the aspect ratio of the camera manually. If this value is 0 the camera is only rendering a 1 pixel vertical line down the screen. It doesn't completely eliminate the rendering cost of two cameras but it does help pretty significantly. 