The following is a tutorial that covers the basics of writing Blueprint code in the Unreal Engine.

# Programming Fundamentals

The following fundamental concepts are important to remember and understand:

### Objects 

In Object Oriented Programming (such as in Unreal), code is defined by Objects, (also referred to as Classes). Objects are repeatable units made up of two parts; variables (and 'components', in this context), and functions (and 'Events', in this context). For example, a 'Player' object may contain an integer to track their health, a float to track their power level, and a boolean to track whether the player is crouching or not. It may also contain a function for taking damage, for attacking, and for entering/exiting the crouch state.

### Objects vs Actors

In Unreal, Objects are classes that can perform some sort of programming function, but only exist in the abstract; they don't have a physical presence within the world or level. **Actors**, however, do. This means actors have variables intrinsic to their existence such as their location, their scale, and whether or not they are visible (to name a few). In addition actors support components.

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

### Events
Most code you write will start with an Event. Think of events like things that happen to a class; for example, in the **Event** I tap you on the shoulder, you might respond by turning your head and asking me what I want. You might respond by grabbing my hand forcefully and angrily. You might respond by telling me to go away. Me tapping you on the shoulder triggered the event call; your response can be defined by the code that follows the event. 

Event nodes are red on top, and will always have an output Execution Line (An outward facing triangle). They may (rarely) have multiple execution lines, and may or may not have other outputs. 

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/7a6f9225-b2e2-4763-9925-b1b580299b02)

The two default event nodes featured on every object are the **Tick** Event and the **Begin Play** event. The BeginPlay node is triggered when the player enters a level, or when a designer hits the green play button; the Tick node is triggered on every single frame before that frame is rendered.

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/a6fc863b-c5b3-4890-9fc8-35e1b145188b)

Actor classes will also have **Hit/Overlap** events for both the actor itself (which triggers when any component is collided with) and ones for specific components. Note that Overlaps have "Begin" and "End", which can execute different code, but Hits only evaluate at the moment of impact. These nodes have other variables provided, most helpfully "other" or "other actor", which is a direct reference to the actor which hit or overlap ours. For example, if an actor hits a wall, we can check the actor's velocity and if it's sufficient, break the wall. Or, if the actor overlaps a fire, we can check to see if that actor is a living being, and damage it if so. Then on the End Overlap event, we can stop damaging the actor. 
Component based overlap and hit events will trigger only when that specific component is interacted with, and not the entire actor. This can be useful if you want an actor to manage multiple responses depending on "zones", or if you want there to be components that are exempt from executing logic.

Lastly, **Custom** Events may also be created, and then called in other sections of the blueprint or [in other blueprints](PUT URL HERE).

### THE EXECUTION LINE

When writing code in normal contexts, execution moves downward, one line at a time. 

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/72276449-f98d-4fa0-9042-7542bedc6919)

Blueprint code defines execution a bit differently; Starting from whatever event is triggered, a white line runs through every node that will be executed.

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/c64f4fa1-4ce1-45aa-9a82-62b4243f026d)

In order to understand the code run on a function, you can follow that white line and read each node that goes along its path. When writing code, you want the next task to be hooked up to the last one in sequence. Most nodes (besides event based ones) will feature an execution pin on the input side, as well as the output side.


### FLOW CONTROL 

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/d82a4193-762f-48d5-a1ea-d6e82ff185e7)

Sometimes, we don't want the execution of our code to be single-file and static. Sometimes we need to leverage context in order to decide what to do. **Flow Control Nodes** allow us to determine how our code executes. 

* The **Branch** is the simplest form of flow control, and chooses which set of code to execute based on whether or not a Boolean value is true or false. Equivalent to an *if* statement in typical programming contexts.
* The **Switch** is a branch that determines its state on either an integer or an enumerator, and thus can have more than just two sets of code to choose from.
* The **Delay** nodes stop execution for a set amount of time, in seconds. Given the supplied time, it will start from there and count down; once it hits zero, execution continues. Retriggerable Delay nodes will restart from the supplied time every single time they're called, meaning their countdowns can be interrupted and reset. Standard Delay nodes will not, and must finish their countdown before a new one can begin. 
* The **For** and **For Each** Loops will fire their 'Loop Body' pins several times. The For Loop executes it for as many times between the start and the end value; the example supplied will execute the Loop Body code 10 times. A For Each Loop instead performs its task for each object in an array; in the supplied example, the For Each loop will fire on every weapon in the list. For Each Loops have an "Array Element" output which allows you to do something with every individual object in that array. Once the Loop has completed its repetitions, the *Completed* pin will fire, and execution flow will continue as normal.
* The **Do Once** node does as it implies, and only executes the code that follows one time, until reset. This is per-instance, meaning if two different actors of the same class have a Do-Once, both actors can perform that action one time each. The *Reset* input lets the Do Once execute once more, While "Start Closed" will, if true, prevent any execution at all until the Do Once gate is reset.
* The **Gate** node also acts as it sounds. Execution Lines should enter at "Enter" and will only be allowed to "Exit" if the Gate is toggled open; which will only happen if *Start Closed* is set to false, or if the *Open* pin is wired into. You can then prevent execution by wiring into the *Close* pin.
* The **Sequence** node allows you to execute multiple sets of code in parallel. This is useful mainly for organizational purposes, but may also be necessary in instances where execution pins terminate. (For example, the "Open" and "Close" nodes on Gates, and the "Reset" pin on Do Once nodes.)
* The **Timeline** node consistently executes the Update pin over a certain amount of time, as specified. Over this time, you can perform multiple functions, such as constantly adjusting the value of a float, or having a custom defined execution pin fire every so often. Once the timeline has reached its end, the Finished pin will fire, and execution flow can continue as normal.

# Application
Now, assume we are writing the "Crouch" function for our player. Player classes typically have several components; the camera we look through, a body mesh, and a collision capsule. The first thing I want to do with our Crouch function is make the player's body play a crouching animation. To do this, I can't just right click and begin typing out a node, because the one I want won't show up. I am not performing an action on the actor itself, but a specific component of that actor; therefore, I need to grab a ## reference to that component. To do so, I can click and drag from the components tab on the left onto the event graph, where a reference will automatically be spawned.

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/a0864610-9138-45e7-87cc-45805f9c6e5b)

Then, from this specific reference, I can drag out from the input pin into empty space. 

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/69cc9a10-132c-4b0a-bc2b-a85edb83baaf)

Now Unreal will understand that I want to execute code on this specific component, and give me functions to match, such as one to change the animation. You will notice that nodes created this way will have a pin called "Target" that corresponds. When you see a "Target" pin on a node, that means the function needs to be performed on an object or component of that type. 

