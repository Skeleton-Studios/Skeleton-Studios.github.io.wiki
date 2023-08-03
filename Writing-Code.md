The following is a tutorial that covers the basics of writing Blueprint code in the Unreal Engine.

### Events
Most code you write will start with an Event. Think of events like things that happen to a class; for example, in the **Event** I tap you on the shoulder, you might respond by turning your head and asking me what I want. You might respond by grabbing my hand forcefully and angrily. You might respond by telling me to go away. Me tapping you on the shoulder triggered the event call; your response can be defined by the code that follows the event. 

Event nodes are red on top, and will always have an output Execution Line (in white). They may (rarely) have multiple execution lines, and may or may not have other outputs. 

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/7a6f9225-b2e2-4763-9925-b1b580299b02)

The two default event nodes featured on every object are the **Tick** Event and the **Begin Play** event. The BeginPlay node is triggered when the player enters a level, or when a designer hits the green play button; the Tick node is triggered on every single frame before that frame is rendered.

![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/a6fc863b-c5b3-4890-9fc8-35e1b145188b)

Actor classes will also have **Hit/Overlap** events for both the actor itself (which triggers when any component is collided with) and ones for specific components. Note that Overlaps have "Begin" and "End", which can execute different code, but Hits only evaluate at the moment of impact. These nodes have other variables provided, most helpfully "other" or "other actor", which is a direct reference to the actor which hit or overlap ours. For example, if an actor hits a wall, we can check the actor's velocity and if it's sufficient, break the wall. Or, if the actor overlaps a fire, we can check to see if that actor is a living being, and damage it if so. Then on the End Overlap event, we can stop damaging the actor. 
Component based overlap and hit events will trigger only when that specific component is interacted with, and not the entire actor. This can be useful if you want an actor to manage multiple responses depending on "zones", or if you want there to be components that are exempt from executing logic.

Lastly, **Custom** Events may also be created, and then called in other sections of the blueprint or [in other blueprints](PUT URL HERE).






