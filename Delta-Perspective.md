# Project Zimbabwe Prototype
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

# Delta Perspective

Looking at the new project, the problem did persist in a different way. The way eyeshifting now works was you would scroll through frequencies like a radio and each enemy's view would be on a certain frequency that you would dial to. When viewing an enemy their camera would get set to a render target and be viewed on the screen. The problem was that once the player finished eyeshifting the render target was still being previewed on the last enemy's camera offscreen, halving the framerate. So the way I fixed this was clearing the render target the moment the player stopped eyeshifting with this code:
![image](https://github.com/user-attachments/assets/5b904463-f377-470d-9d59-6fcfc176842c)
 This solved the problem but introduced a new one. Now when the player begins eyeshifting again, the camera view would be frozen until they re-dial into the correct frequency. I solved this by just telling the player class to process a scroll input when they begin eyeshifting to immediately refresh the last viewed frequency. 

The next step after fixing the first issue with eyeshifting was to improve performance on the player's end. When eyeshifting you lose complete control of the player and cannot move or interact with anything as them so it would be safe to disable the player camera to improve framerates while eyeshifting. Unfortunately there is one pretty major roadblock, being that for whatever reason, unreal refuses to let you disable the player camera. Even if you force the camera to be destroyed there will be a backup on that is rendered. This was a tricky situation because it meant either I would need to physically move the player's camera to the eyeshifted enemy or I would need to get a bit creative. Since I would rather die than try to rewrite how eyeshifting works I decided to get creative. Unreal has an option for you to constrain a camera's aspect ratio. 

![Screenshot_20241030_141455](https://github.com/user-attachments/assets/d69c5be7-5715-45a5-a29a-ede01cfb1ddc)
This allows the developer to specify the aspect ratio of the camera manually. If this value is 0 the camera is only rendering a 1 pixel vertical line down the screen. It doesn't completely eliminate the rendering cost of two cameras but it does help pretty significantly. 