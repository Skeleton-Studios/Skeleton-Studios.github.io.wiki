Included in the Skeleton Studios Starter Plugin is a set of classes: `StateMachine_Base`, `BehaviorState_Base`, and `StateTransition_Base`. These are the three building blocks that an AI programmer can use to create a state-machine driven AI. In opposition to Unreal's default Behavior Trees, State Machines are extremely intuitive, and provide what's essentially a 'template' for creating new behaviors and the rules that govern which behavior an enemy exists in. 

You can find documentation on each individual class on the following pages: [State Machine Base Class](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Machine-Base-Class), [Behavior State Base Class](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/Behavior-State-Base-Class), [State Transition Base Class](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Transition-Base-Class).

A good way to both visualize State Machines AND outline your enemy classes is to create an AI Web, using a pencil-and-paper or art program. An example of the DeltaP Sniper's AI Web is included below: 

![sniper_statemachine](https://github.com/user-attachments/assets/c2369931-af2d-4393-abba-4f8d76433d7c)


You will want to create an AI Web like this to guide the code you will need to create on a high level. Each box on this graph represents a **State**, which can be thought of as the current mode of operation for that enemy. An Idle State, an Alert State, a Chasing State, and an Attack State are some commonly thought of states. 

The arrows between each state are **Transitions**, which are circumstances that bring the AI from one state to the other. For example, spotting the player might take the AI from its Idle State to its Alert State. Then the completion of the alert animation will take that AI from the Alert State to the Chasing State. 
