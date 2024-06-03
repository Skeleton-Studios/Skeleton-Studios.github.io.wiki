In Blueprints, you will generally end up writing one of three different types of code, on order of frequency; Events, Functions, and Macros. These are defined on the page for [Writing Code](); this page serves to understand which one you should use and why.

# A Quick word on Scope



# When to prefer Events

Event code, as explained in its section, is primarily used in the _event_ that some thing takes place. A key being input, an actor being hit with a bullet, etc, all of these things are events that will have responses. Event code supports delays and timelines, meaning that if you need something to happen over time, you will likely need to put it on an event track. Events are also agnostic to any other code; they don't wait for each other, or even for themselves. Multiple events can fire at once, at different times, and an event can be fired multiple times in quick succession. For this reason, Events have some common pitfalls, such as Race Condition, where an event fails because another event executes its code faster or slower than expected. 

[I should probably move this to a section called "debugging quick reference" or something] As an example of Race Condition, say your character takes more damage while he is on fire. Now, suppose your character has two events; one that processes getting hit by a bullet, and one that processes getting set on fire. The event that receives the hit will apply its damage penalty instantly; it checks for a boolean variable called `IsOnFire`, and if that variable is true, it will double that damage before applying it. The event that sets the player on fire sets the value of `IsOnFire`, but notably this boolean is only set after the burning animation completes on the player, meaning it waits a few seconds before having its state changed to true. You may already seee the issue; if a player is in the middle of their ignite animation, and they're shot, the damage multiplier will not be applied, because the animation must finish before the value of IsOnFire is set to true. When writing events, you will have to take care to consider situations like this and understand when one event might start or finish executing its code before another does, and what consequences this may have. 

# When to prefer Functions

Function code has one major and very important advantage to Event code; function code _must_ complete its execution before code execution can continue. Specifically, this means that anything returned by the function must be returned before any code after it on the execution line will run. Obviously, this makes Race Condition significantly less likely to occur. Functions should be used whenever you _need_ a value to be calculated or a task to be performed before execution continues. For example, if a AI-controlled NPC is patrolling a series of points, you might want a function to figure out what the next point to go to is. This way, you can ensure this calculation is actually performed before you tell the AI to go to that next location.

# On Macros

Macros are, simply, a repeatable piece of event code. They function exactly like event code, and do not have a unique scope. 