## OVERVIEW

The `StateTransition_Base` is a class that defines the conditions that move an AI into a new state.

## EVENTS AND FUNCTIONS

Transitions don't typically have their event graph populated, and are instead mainly controlled by three functions:

![image](https://github.com/user-attachments/assets/5e5c0081-5aae-4624-8eec-03f2f7368361)

## **CanTransitionBeTaken**
Is a function that returns a boolean, and is called every frame. If the condition returned is true, the transition will be considered valid, and the state machine will exit its current state and enter the next state. This is where you might want to write the code that decides whether a transition's event actually occurred. For example, a line of sight check between it and the player, that returns true if the player is at a certain angle and not behind a wall.

## **GetNextState** 
Defines what that next state actually is. While most times you can simply populate the return value with the relevant state, this exists as a function for cases where you'd need to perform a check or some sort of other code to determine what that next state is. That way, a transition can conditionally exit to either one state or the other.

In addition, this code is guaranteed to run prior to exiting the current state. If a transition is used on multiple states, this effectively guarantees that whatever happens in this function will always happen when any of those states are exited. This avoids having to duplicate the code and place it on all of those states' **OnStateExit** event call.

Note that if **GetNextStateMachineDefinitionName** is defined and returns a non-empty string, it will override **GetNextState**.

## **GetNextStateMachineDefinitionName**
If defined will, instead of transitioning to the state specified by **GetNextState**, search for a [State Machine Definition](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Machine-Definition) defined on the [State Machine Base Class](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Transition-Base-Class) that matches the string name you return from this function, and push it onto the state machine running state stack.

## VARIABLES

![image](https://github.com/user-attachments/assets/b0214f51-3a19-4521-89c8-c319784d4210)

This class has two major variables.

Just like on the [Behavior State Class](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/Behavior-State-Base-Class), the `Controlled Pawn` and `AI Controller` variables are both helper variables that have stored the relevant information for whatever class this transition is governing. If you need to call a function on either the pawn or controller, utilize this variable and cast it to the expected class type, or use an interface call, etc. 





