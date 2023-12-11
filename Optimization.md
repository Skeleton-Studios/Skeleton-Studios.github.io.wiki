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
    * VRAM - Similar to dedicated memory/RAM, VRAM is the memory specifically allocated to your GPU. Typically you will have less VRAM than standard RAM, rendering it a valuable resource to preserve along with the fact that exceeding the allocated amount of VRAM will eat into the system memory as it attempts to compensate. 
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
* `stat gpu`- Shows a lot of stats related to what is taxing the GPU, extremely useful when GPU bottlenecked. *Remember: anything related to `Slate` or `SlateUI` is related to the engine's interface, these values do not exist in an actual development packaged build and this command will overall be more accurate outside of the engine.*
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

When creating materials we also typically remove the [Specular](https://docs.unrealengine.com/4.27/en-US/Resources/ContentExamples/MaterialNodes/1_3/) on the material since we typically don't utilize reflections in our games.

### LODs

LODs or Level Of Detail are a modification done to a static mesh in Unreal that aim to preserve the visual quality when the player is close to the object and will reduce the quality of the mesh when the player is far away. This is done by swapping in lower detailed models based on how much area of the screen the object is taking up. You can create LODs for a static mesh by into the Static Mesh Editor for said mesh and head to the *LOD Settings* section in the detail panel.

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/90489575/8acee482-4618-405a-ab86-eba42644c192)

Unreal has a feature that will create LODs for you. A lot of the time this can get the job done, especially for geometrically simple meshes. You can do this by increasing the number in the *Number of LODs* slider and hitting apply. After that you can preview said LOD in the Static Mesh Viewport by selecting the desired LOD value. LODs are a zero-based system, meaning that they start with 0 and increase from there. By default, LOD Auto will be the default option, simulating the real change in LODs based on screen size. 

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/90489575/f421800f-8212-49b1-9c7c-8c5f3c773636)

If the LODs that Unreal provides are not sufficient or destroy your mesh *it happens.* Then you might need to utilize the other option to create LODs, creating them manually and importing them into Unreal. The way I do this is open a copy of the desired mesh in Blender. *I am explaining this under the assumption you have experience using Blender.* For this example I will be using the "newtree" asset from *On Your Hands.* Once opened in Blender I will create a copy of the model respective to the amount of LODs I will be making, In this case I will make 4. To simplify things I will rename each copy the name of the model followed by LODx.

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/90489575/c1da7914-1115-4fc7-bece-bb151334072a)

To actually create the LODs I will select the desired LOD I want and apply whatever modifiers necessary to reduce the quality of the model to your desired amount. I typically use the *Decimate* modifier and all 3 of the sections work great to achieve the desired effect. To make things easier to see I typically use the wireframe overlay. 

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/90489575/2c5d856d-fdf7-4557-b28f-6d4a4b1a0a9e)

Because Unreal is really weird and specific about things we need to do some stuff in Blender before we can export. First we will want to create an Empty and parent all of the LODs to that object.

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/90489575/4ca8f4c0-e97a-4214-924c-e43e971a4a00)

Next we will want to create a new custom property for the empty. It will be a string called "fbx_type" and a default value of "LodGroup." Once the property is created make sure the 1.0 value is corrected to LodGroup. Doing all this tells Unreal this file is a group of LODs.

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/90489575/4b1f8ae0-08ca-4aad-9afa-7f9c753a7a23)

Once you export your model as an .fbx make absolutely sure you select the *Custom Properties* option in the Include section. After that you are all done with everything in Blender and can begin the import into Unreal.
Once you are in Unreal you will want to drag the .fbx file into the Content Browser and the FBX Import Options panel will appear. It is very important that in this panel you select "Import Mesh LODs" as true and that you do **not** have "Build Nanite" enabled. Nanite does not work with meshes that have LODs and vice versa. If your model in Blender had no materials or textures make sure to deselect the respective options in the import options ("Do Not Search, Do Not Create Material" and deselect "Import Textures")
