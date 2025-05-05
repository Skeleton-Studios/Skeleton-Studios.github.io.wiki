# OVERVIEW

The `BehaviorState_Base` is a class that defines the operation of the behavior state an AI can be in. It also includes a list of transitions that can move the AI out of that state and into another. 

# EVENTS AND FUNCTIONS

The Behavior State defines five different event calls that you can populate:

![image](https://github.com/user-attachments/assets/09619fb1-6040-4088-a12a-b1956d89c154)

## On State Entered
Informs what the AI does when the state is entered. For example, when the Utach enters its investigate state, its eye color changes, and it begins speaking its searching sound. This gets called once on state entry.

## On State Update
Called on every frame, so long as that state is valid (none of its transitions have occurred). It can be thought of as the "Event Tick" for the behavior state.

## On State Exit
Called on the first frame in which one of the state's transitions is evaluated to be true. This informs what the AI does upon leaving this state.

## On State Paused
Called whenever the state is about to be paused, but will have its execution resumed later. This allows you to pause things or save off some state that you can use later when resuming. 

## On State Unpaused
Called whenever the state is resumed after being paused. You can unpause things here.

## Timer handling for Pause and Unpause
***Note that timers are automatically paused and unpaused if they are created with Create AI Timer.***

In addition, you will also likely make use of the **Create AI Timer** function. This function works by supplying it a `Function Name`, a `Time`, and whether or not that timer is `Looping`. The `Function Name` should be exactly the same as a corresponding custom event that you also create; once the timer is fully depleted (or every time the timer is fully depleted, in cases where it loops), that custom event will be called. 

Note that these timers exist independently of the Update function call and will not be controlled by it. If you want to directly control the timer's countdown, you may consider using the **Decrease Timer** function from the [Custom Functions](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/Custom-Functions) instead. 


# VARIABLES

This class has three important variables. One will need to be set, while the other two are helpers to perform actions in your code:

![image](https://github.com/user-attachments/assets/7d3add39-4a20-45f5-afa2-59caa376c759)

The `StateTransitions` array is a list of every transition that exits this state and enters a new one. Essentially, the conditions in which this state will be exited. If you look back at your [AI Web](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Machines), this is every arrow that is pointing away from your current state box and into a new one. This defines what transitions get checked on the state machine. 

The `Controlled Pawn` and `AI Controller` variables are both helper variables that have stored the relevant information for whatever class this state is controlling. If you need to call a function on either the pawn or controller, utilize this variable and cast it to the expected class type, or use an interface call, etc. 





