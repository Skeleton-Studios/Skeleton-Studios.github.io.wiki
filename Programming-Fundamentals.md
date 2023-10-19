The following is a tutorial that covers the basics of writing Blueprint code in the Unreal Engine.

# Programming Fundamentals

The following fundamental concepts are important to remember and understand:

### Objects 

In Object Oriented Programming (such as in Unreal), code is defined by Objects, (also referred to as Classes). Objects are repeatable units made up of two parts; variables (and 'components', in this context), and functions (and 'Events', in this context). For example, a 'Player' object may contain an integer to track their health, a float to track their power level, and a boolean to track whether the player is crouching or not. It may also contain a function for taking damage, for attacking, and for entering/exiting the crouch state.

### Objects vs Actors

In Unreal, Objects are classes that can perform some sort of programming function, but only exist in the abstract; they don't have a physical presence within the world or level. **Actors**, however, do. This means actors have variables intrinsic to their existence such as their location, their scale, and whether or not they are visible (to name a few). In addition, actors support components.

### Components

Components can be understood as sub-objects that are attached to actors and have their own variables and functions associated. For our Player, some common components will be the Camera, which we look through while playing, the Skeletal Mesh, which is the visual for our character, and the collision capsule, which calculates collision interactions. Let's further narrow down our example to a third person character. All actors and most components have an inherent variable called 'visibility' which determines whether they're rendered or not. If the player actor has its visibility set to false, all components will be hidden; which isn't what we want (unless it is), as it also hides the player mesh. Instead, we set the visibility of the actor to true, which then passes the question on to the components; each one has its own separate visibility variable. Now, we can set the value to "false" on the camera and collision components, and "true" on the player mesh. When playing the game, only the player mesh will be seen.

### Understanding Scope

As described above, components have their own unique variables that apply only to their existence, and not the existence of the actor it's attached to, nor any other components. There are also functions on these components that work the same way. 

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/c8f8c910-6b8a-45c8-ab45-559e43ff14be)

Our player class is an Actor, which means anything that may be done to an actor may also be done to our player. "DestroyActor", "SetActorLocation", "LineTraceByChannel", etc, all of these may be performed on that actor. On the other hand, actions like "Set Animation" or "Set Material" may only be performed on a component. These actions are within the scope of that component, and so a reference to that component must be used to perform that action.

In yellow, you can see that most nodes ask to specify a *Target*. All these nodes also have a pin that asks for a *Target* as an input. This means that the node needs to know *what* it's performing its intended action on, as an input. The SetMaterial node tells us that we're changing the material on a component, but we need to know which one, so we specify that via the target pin. 

For a practical example of this, see *Application* further down. 

# Nodes

An understanding of Blueprint nodes:

### Anatomy of a Blueprint Node

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/d4f7189e-d073-487a-941a-858266c7c4d5)

This is a generic blueprint node. On the left in red, you see the **input side;** this is where you want to pass in the information that helps the code perform its function. To go back to our television example, the input side of the 'ChangeBrightness' function might ask for a float, telling the TV what brightness value we want it to be changed to. On the right in orange, is the **output side**, where our function gives us any information we might need to work with. 