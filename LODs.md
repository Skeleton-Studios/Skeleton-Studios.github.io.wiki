LODs or Level Of Detail are a modification done to a static mesh in Unreal that aim to preserve the visual quality when the player is close to the object and will reduce the quality of the mesh when the player is far away. This is done by swapping in lower detailed models based on how much area of the screen the object is taking up. You can create LODs for a static mesh by into the Static Mesh Editor for said mesh and head to the *LOD Settings* section in the detail panel.

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/90489575/8acee482-4618-405a-ab86-eba42644c192)

Unreal has a feature that will create LODs for you. A lot of the time this can get the job done, especially for geometrically simple meshes. You can do this by increasing the number in the *Number of LODs* slider and hitting apply. After that you can preview said LOD in the Static Mesh Viewport by selecting the desired LOD value. LODs are a zero-based system, meaning that they start with 0 and increase from there. By default, LOD Auto will be the default option, simulating the real change in LODs based on screen size. 

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/90489575/f421800f-8212-49b1-9c7c-8c5f3c773636)

With newer versions of Unreal, the editor now gives the user a lot more granular control of how the engine automatically generates LODs. Along with adjusting the screen size you can now choose if the engine should reduce the model's triangles or by it's vertices. Then the user can adjust the desired amount of triangles/vertices and a cap on that number. This makes it a lot easier for you to adjust a overtuned or broken model in the editor without needing to open up Blender or a dedicated modeling program just to achieve the desired affect. While it is not perfect, it is a welcome change that I have already taken advantage of with _Delta Perspective_. 

![image](https://github.com/user-attachments/assets/22535b97-bab5-40ec-b343-2487a82debde)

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
