This is a struct that contains a definition of a state machine. These structs are used by the [State Machine Base Class](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Machine-Base-Class) to create [State Machine Running State](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Machine-Running-State-Class) instances.

![image](https://github.com/user-attachments/assets/3abed5e7-ab22-4704-9b82-d18f5166586d)

These contain
* A name to uniquely identify it.
* List of global transition classes.
* List of behavior state classes.
* Initial behavior state class to enter.

Each [State Machine Base Class](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Machine-Base-Class) contains an array of State Machine Definitions, and can swap between executing different definitions by using the `Force State Machine By Name` event. See [State Machine Base Class](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/State-Machine-Base-Class) for more information on how this works.

For example, the Utach class contains the following state machine definitions

![image](https://github.com/user-attachments/assets/4877c32f-2fb5-42d2-9187-771eba4ccfdf)

The first definition, named "Base", contains the Utach's normal behavior. 
The second definition, named "Alert", defines a different set of states and transitions to manage the Utach's Alert behavior.
