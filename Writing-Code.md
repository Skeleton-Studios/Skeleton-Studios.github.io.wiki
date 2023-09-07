The following is a tutorial that covers the basics of writing Blueprint code in the Unreal Engine.

### Programming fundamentals

The following fundamental concepts are important to remember and understand:

**Objects** - In Object Oriented Programming (such as in Unreal), code is defined by Objects, (also referred to as Classes). Objects are repeatable units made up of two parts; variables (and 'components', in this context), and functions (and 'Events', in this context). For example, a 'Television' object may contain a float that tracks its price, a pair of integers that track its screen resolution, and a boolean that tracks whether the television is on or off. It might also contain a function that walks through all the steps the TV takes to turn on, or a function that changes which input channel it reads information from, or even its brightness.

### Anatomy of a Blueprint Node

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/d4f7189e-d073-487a-941a-858266c7c4d5)

This is a generic blueprint node; these can be spawned in by **Pressing the Right Mouse Button** while on the Event Graph. You can either type in the name of the function you're looking for, or search within the dropdowns. On the left in red, you see the **input side;** this is where you want to pass in the information that helps the code perform its function. To go back to our television example, the input side of the 'ChangeBrightness' function might ask for a float, telling the TV what brightness value we want it to be changed to. On the right in orange, is the **output side**, where our function gives us any information we might need to work with. 

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/a93191d8-6cce-4101-9e29-8f3cd3eba796)

Assume we are writing the "TurnOn" function for our Television. Also assume that our Television has four separate components; a light to indicate the TV is on, a screen, a frame, and an input panel that receives our HDMI/Display-Port/VGA/whatever cable and interprets the data. The first thing I want to do with our TurnOn function is make the indicator light glow. To do this, I can't just right click and begin typing out a node, because the one I want won't show up. Because I am doing something to a specific component, I need to grab a specific reference to it. To do so, I can click and drag from the components tab on the left onto the event graph, where a reference will automatically be spawned.

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/80aff602-d195-4840-a2de-dbbdfaa7bfaf)

Then, from this specific references, I can drag out from the input pin into empty space. 

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/69cc9a10-132c-4b0a-bc2b-a85edb83baaf)

Now Unreal will understand that I want to execute code on this specific component, and give me functions to match, such as one to change the material of the light to one that glows. You will notice that nodes created this way will have a pin called "Target" that corresponds. When you see a "Target" pin on a node, that means the function needs to be performed on an object or component of that type. 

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



