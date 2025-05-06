This is a struct that contains a definition of a state machine. These structs are used by the [State Machine Base Class](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Machine-Base-Class) to create [State Machine Running State](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Machine-Running-State-Class) instances.

![image](https://github.com/user-attachments/assets/3abed5e7-ab22-4704-9b82-d18f5166586d)

These contain
* A name to uniquely identify it.
* List of global transition classes.
* List of behavior state classes.
* Initial behavior state class to enter.

## `GlobalTransitions` 
Includes any State Transition that can be taken regardless of the enemy's current state. For example, the hurt or death transitions will likely be added to this list. If an enemy can be stunned, or can be alerted in such a way that overrides their other behaviors, it would also need to exist here. Note that the Global Transition list cannot currently be blocked by a specific state.

## `BehaviorStates`
An array that contains all the behavior states the enemy can be in. **This array by default only exists for organizational purposes**; to help you keep track of which states belong to which actor. The state machine will function without it!

## `InitialState`
The state your AI starts in. Unlike the other two, this field *must* be populated for the State Machine to operate properly. This state (and its transitions) will help decide what the State Machine chooses to do on each frame.

Each [State Machine Base Class](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Machine-Base-Class) contains an array of State Machine Definitions, and can swap between executing different definitions by using the `Force State Machine By Name` event. See [State Machine Base Class](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Machine-Base-Class) for more information on how this works.

For example, the Utach class contains the following state machine definitions

![image](https://github.com/user-attachments/assets/4877c32f-2fb5-42d2-9187-771eba4ccfdf)

The first definition, named "Base", contains the Utach's normal behavior. 
The second definition, named "Alert", defines a different set of states and transitions to manage the Utach's Alert behavior.
