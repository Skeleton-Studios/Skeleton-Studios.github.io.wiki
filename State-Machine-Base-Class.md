# OVERVIEW

The `StateMachine_Base` is an AI controller that automatically integrates the State Machine code. You will want to extend this class when creating a new AI, using it as the basis for that AI's controller. (For Delta Perspective, you will instead want to extend the `DeltaP_Controller_Base` class.) 

# EVENTS AND FUNCTIONS

The State Machine contains a number of event calls that might be useful outside its own private context. 

![image](https://github.com/user-attachments/assets/650bcefc-1b81-4695-b62a-d05fcad6f060)

## On Lobotomy
An event call that can enable or disable AI execution. The parameter `Allow AI Execution` decides exactly that, whether to turn on or off the state machine. This function contains code to pause/unpause any active timers on the current behavior state class (depending on if we want to stop or start execution, respectively). If there is no 'current' behavior state class (for example, if AI Execution is immediately halted), the event instead attempts to spin up the initial state when execution is enabled.

## Force State
Attempts to force the AI into the state supplied in the event call. It currently does not have a handle for if this state is invalid, so use it with caution; this class should only ever be used in a debug context, or in limited, highly-tested scripting instances. 

## Force State Machine
Forces a new state machine on the AI's state machine stack, by passing in a [StateMachine Definition](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Machine-Definition) as the argument. The current state machine that is running will be paused, and the new one will be started in its initial state. **Pop Current State Machine** can be used to exit this newly pushed state machine and resume the old one.

## Force State Machine By Name
Forces a new state machine on the AI's state machine stack, by finding a state machine definition by its name stored within the `StateMachineDefinitions` variable. The behavior is otherwise the same as **Force State Machine**.

## Pop Current State Machine
Stops execution of the current state machine on top of the state machine stack, and resumes execution of the state machine that was running before it was pushed. If there is only one state machine on the stack, this call will fail.

# VARIABLES

This class has two variables that can be populated:

![image](https://github.com/user-attachments/assets/91188b5b-9e35-4a11-a0ec-4278de9fc622)

## `StateMachineDefinitions`
This contains an array of [StateMachine Definition](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Machine-Definition) that this state machine can execute. The first definition in this list is always the state machine that is first executed. Other state machines in this list can be executed by using the **Force State Machine By Name** event and passing the name of the state machine definition. An example of this variable would look like:

![image](https://github.com/user-attachments/assets/b9582cd6-d563-4dc6-8bac-6a830b23e1cf)

This is for the sniper, and it contains one definition that defines the sniper's main behavior. The definition has the name "Base". When the sniper's AI starts, it will immediately enter into this state machine definition using the initial state `Sniper_Idle`.

A different example, from the Utach:

![image](https://github.com/user-attachments/assets/ddbdaf80-c896-438c-923d-12d6c9137bda)

This defines two state machine definitions, one called "Base" and another called "Alert". The Utach will start executing the Base definition first. It can transition to executing the "Alert" definition by a call to **Force State Machine By Name** with "Alert" as the parameter. This alert definition is used to handle different behavior for an "Alert" Utach.

## `Lifecycle`
Holds a [State Machine Lifecycle](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Machine-Lifecycle-Base-Class) class that will be created when the AI starts. This class has functions that will get called when various state machine events occurr.

# HOW IT WORKS

The state machine starts by at first calling **On State Entered** on the state supplied by the `InitialState` variable. (You can learn more about this on the [Behavior State Base Class](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/Behavior-State-Base-Class) page.) Then, on each frame, it evaluates all the transitions that are linked to that state (and any global transitions). If any of those transitions can be taken, it calls the **On State Exit** function on the current state, updates the current state to the one that transition points to, and then calls **On State Entered** on the newly entered state. If none of the transitions can be taken, it instead calls **On State Updated** on the current state. This way, the machine on each frame either moves between states, or iterates a currently active one. 