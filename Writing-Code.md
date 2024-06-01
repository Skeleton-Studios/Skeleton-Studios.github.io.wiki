For a detail of some prerequisite concepts you should understand before trying to read this article, see [Programming Fundamentals](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/Programming-Fundamentals).

__
### Events
Most code you write will start with an Event. Think of events like things that happen to a class; for example, in the **Event** I tap you on the shoulder, you might respond by turning your head and asking me what I want. You might respond by grabbing my hand forcefully and angrily. You might respond by telling me to go away. Me tapping you on the shoulder triggered the event call; your response can be defined by the code that follows the event. 

Event nodes are red on top, and will always have an output Execution Line (An outward facing triangle). They may (rarely) have multiple execution lines, and may or may not have other outputs. 

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/7a6f9225-b2e2-4763-9925-b1b580299b02)

The two default event nodes featured on every object are the **Tick** Event and the **Begin Play** event. The BeginPlay node is triggered when the player enters a level, or when a designer hits the green play button; the Tick node is triggered on every single frame before that frame is rendered.

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/a6fc863b-c5b3-4890-9fc8-35e1b145188b)

Actor classes will also have **Hit/Overlap** events for both the actor itself (which triggers when any component is collided with) and ones for specific components. Note that Overlaps have "Begin" and "End", which can execute different code, but Hits only evaluate at the moment of impact. These nodes have other variables provided, most helpfully "other" or "other actor", which is a direct reference to the actor which hit or overlap ours. For example, if an actor hits a wall, we can check the actor's velocity and if it's sufficient, break the wall by using the reference provided to us in 'other actor'. Or, if this class is a raging fire and an actor overlaps it, we can check to see if that actor is a living being, and damage it if so. Then on the End Overlap event, we can stop damaging the actor. 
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

