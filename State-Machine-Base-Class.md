## OVERVIEW

The `StateMachine_Base` is an AI controller that automatically integrates the State Machine code. You will want to extend this class when creating a new AI, using it as the basis for that AI's controller. (For Delta Perspective, you will instead want to extend the `DeltaP_Controller_Base` class.) 

## EVENTS AND FUNCTIONS

The State Machine contains two event calls that might be useful outside its own private context. 

![image](https://github.com/user-attachments/assets/37fe7ae3-a809-4c16-87d6-402b2a76c459)

**On Lobotomy** Is an event call that can enable or disable AI execution. The parameter `Allow AI Execution` decides exactly that, whether to turn on or off the state machine. This function contains code to pause/unpause any active timers on the current behavior state class (depending on if we want to stop or start execution, respectively). If there is no 'current' behavior state class (for example, if AI Execution is immediately halted), the event instead attempts to spin up the initial state when execution is enabled.

**Force State** attempts to force the AI into the state supplied in the event call. It currently does not have a handle for if this state is invalid, so use it with caution; this class should only ever be used in a debug context, or in limited, highly-tested scripting instances. 



## VARIABLES

This class has three variables that can be populated, two optional and one required:

![image](https://github.com/user-attachments/assets/6d7abcce-87ad-497b-8155-91b30dd29eaf)

`GlobalTransitions` includes any State Transition that can be taken regardless of the enemy's current state. For example, the hurt or death transitions will likely be added to this list. If an enemy can be stunned, or can be alerted in such a way that overrides their other behaviors, it would also need to exist here. Note that the Global Transition list cannot currently be blocked by a specific state.

`BehaviorStates` is an array that contains all the behavior states the enemy can be in. **This array by default only exists for organizational purposes**; to help you keep track of which states belong to which actor. The state machine will function without it!

Lastly is `InitialState`, which is the state your AI starts in. Unlike the other two, this field *must* be populated for the State Machine to operate properly. This state (and its transitions) will help decide what the State Machine chooses to do on each frame.


## HOW IT WORKS

The state machine starts by at first calling **On State Entered** on the state supplied by the `InitialState` variable. (You can learn more about this on the [Behavior State Base Class](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/Behavior-State-Base-Class) page.) Then, on each frame, it evaluates all the transitions that are linked to that state (and any global transitions). If any of those transitions can be taken, it calls the **On State Exited** function on the current state, updates the current state to the one that transition points to, and then calls **On State Entered** on the newly entered state. If none of the transitions can be taken, it instead calls **On State Updated** on the current transition. This way, the machine on each frame either moves between states, or iterates a currently active one. 