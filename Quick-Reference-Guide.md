When opening an object class in the unreal engine, you should be greeted with a window looking something like this:
![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/629e97da-1988-469d-a0d5-2ae9d2a7dbdd)

Highlighted in red are the three tabs that will appear by default; **Viewport**, **Construction Script**, and **Event Graph**.

The **Viewport** tab will only appear on objects that inherit the 'actor' class. You can check this in the area highlighted in green. For more information on inheritance, check out [Actor Types and Inheritance](PUT URL HERE). The Construction Script tab is a special function; you can learn more about it on its dedicated page, [Understanding the Construction Script](PUT URL HERE).

# THE VIEWPORT
![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/e698f6ce-3329-442d-bbd8-2f59fdd79633)

Highlighted in red is the Components tab. This contains a list of every component of the actor, which is a series of (typically visible) parts of an actor. For example, here we have a skeletal mesh component representing the gun, which is its visible model. We also have a Sphere Collision which represents its Hit-box.  On the top of the Components tab will always be the actor itself, denoted by (Self) at the end of its name. 

In green you'll notice an arrow, and the fact that the component below has its name indented. This is a **Hierarchy**. The top component is referred to as the *Parent* or *Owner* and the bottom as the *Child*. Children will inherit at least one aspect from the parent, such as the position, scale, or visibility. 

In orange is the Viewport itself, where one might actually preview the way the actor will look, and can modify the location, etc of its components visually. **Holding The Right (or left) Mouse Button** and **Moving the Mouse** will rotate the camera; **Moving the mouse** while holding the **Middle Mouse Button** will pan it; and the **W/A/S/D** Keys will move the camera around. 

In yellow is the Details panel. When the actor itself is selected (remember, this is denoted by (Self) in the list of components), it will display class defaults; when a component is selected, you will gain access to settings for that component, such as changing its model, texture, physics status, or collision. 

# THE EVENT GRAPH
![image](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/assets/33642481/0fa822e0-4aad-41c8-b23c-294253f4fc53)

Highlighted in red is the blueprint space. Here is where the majority of your code, particularly your [Event](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/Writing-Code#events)-based code will be written. **Holding The Right Mouse Button** and **Moving the Mouse** will pan the graph; **Holding The Left Mouse Button** and **Moving the Mouse** will box select code; and pressing **Ctrl+F** will spawn the search dialogue. These are simply useful for navigation. For writing code, see [Writing Code](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/Writing-Code).


Highlighted in orange is the graph outliner. Here, you can create other graphs for purposes of organization. A new graph is essentially just a new canvas to put code on; it's purely cosmetic, but it's good to use for the sake of organization, readability, and engine performance. Expanding the dropdown next to each graph will display a list of every event on that graph. Clicking on that event will quickly jump to it. This is good to reference *what* events are in a class, and see the event definition without having to move through the blueprint. 

Highlighted in yellow are the Function and Macro tabs. On these tabs you'll find the functions and macros defined for the class. Clicking on anything in this list will open a separate tab and bring you to the definition. An understanding of the difference can be found in [Functions vs Events vs Macros](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/Functions-vs-Events-vs-Macros).

Highlighted in green is the Variables Tab. Here, you'll see a list of default (and possibly custom) categories that certain variables are assigned to, as well as any loose variables. In purple is the variable's type, and in pink is whether the variable is instance editable, which tells you whether that variable is something a level designer can modify when placing the actor in world. More information on variables and their manipulation can be found in [Writing Code](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/Writing-Code).

Highlighted in (Light) blue is the Event Dispatchers tab. Here, event dispatchers can be created and viewed. More information on them can be found in [Writing Code](https://github.com/Skeleton-Studios/Skeleton-Studios.github.io/wiki/Writing-Code) and [Interfaces, Casting, Blueprint-to-Blueprint communication](PUT URL HERE).

Lastly, in indigo is the "compile" button, which causes the engine to check for (some) errors and process your code. 

