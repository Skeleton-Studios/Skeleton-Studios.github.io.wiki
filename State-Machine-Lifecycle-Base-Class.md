This class is designed to allow you to customize the execution of state machines by letting you run code when various state machine events happen. You can even override the next state when a transition occurs.

The following lifecycle methods are available

![image](https://github.com/user-attachments/assets/51c36008-aa5b-4aec-9596-74f654f527c7)



## `OnEnterStateMachine`
![image](https://github.com/user-attachments/assets/58f267e3-5886-442b-9baf-688b004bc39e)

Called whenever the state machine is about to enter a new [State Machine Definition](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Machine-Definition). This will be triggered by the `Force State Machine` and `Force State Machine By Name` events.

## `OnExitStateMachine` 
![image](https://github.com/user-attachments/assets/42244bfd-6848-4fae-8c6d-cd04373fc965)

Called whenever the state machine is exiting a [State Machine Definition](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Machine-Definition), and resuming execution of the previous one. This will be triggered by the `Pop Current State Machine` event.
 
## `OnEnterState` 
![image](https://github.com/user-attachments/assets/cd05d277-aa5e-4389-b55f-f7f52d0b8a3b)

Called whenever the state machine is about to begin execution of a new state. This will happen whenever a transition occurs, or if the `Force State` event is used to force execution of a specific state.

## `OnExitState` 
![image](https://github.com/user-attachments/assets/4a0cca81-7c90-44ce-984d-cbd1f73d6042)

Called whenever the state machine is stopping execution of its current state in order to begin executing a new state. `OnExitState` will always be followed by an `OnEnterState`.

## `OnPauseState` 
![image](https://github.com/user-attachments/assets/bd7a7cc9-4da5-4ff2-9d02-22d472e0d8b5)

Called whenever a state is being paused. This will happen whenever the `On Lobotomy` event is called with `true` to disable AI execution, pausing the current state. It will also happen whenever a new [State Machine Running State](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Machine-Running-State) is pushed onto the state machine running state stack to pause the current state before the new state machine running state begins execution.

## `OnUnpauseState` 
![image](https://github.com/user-attachments/assets/7bc4bf76-0440-4c6d-ad50-c1901d2ff7f0)

Called whenever a state is being paused. This will happen whenever the `On Lobotomy` event is called with `false`, resuming execution of the current state. It will also happen whenever the current [State Machine Running State](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Machine-Running-State) is popped from the state machine running state stack, and the previous state machine running state has execution resumed - whatever state it previously had running when it was paused will be resumed.

## `OnStateTransition` 
![image](https://github.com/user-attachments/assets/8063d7e1-0323-4d22-816c-94538af77b1b)

Called whenever a state transition is being processed. This will run for global and non-global state transitions. It also allows you to change the state that will be transitioned to, if there is some special logic that might otherwise be hard to implement.

For example, the Utach's lifecycle has a function to override a transition to the `Utach_Patrol` state instead to a `Generic_State_PopStateMachine` while running in the Alert state machine definition.
This causes it to pop the "Alert" state machine definition and return to the "Base" state machine definition, rather than entering the `Utach_Patrol` state while still remaining in the "Alert" state machine definition.

![image](https://github.com/user-attachments/assets/d88a99dc-8a1e-49af-9a0c-245dc31a2656)

This logic would otherwise be difficult to implement, as it would require modifications to several Utach state and transition classes.

