# OVERVIEW
Class to manage alerting a group of NPCs at once, and managing the lifecycle of the alert. The alert location is set to where the AlertManager is situated in the world. It currently uses the Noise Location for NPCs to make them go to the alert location, and will force them all to transition to their Alert state machines on start.

It is used by spawning an instance of it in the world at the location you want the NPCs to use as their alert location. This is passed in the Spawn Transform variable.

![image](https://github.com/user-attachments/assets/99f059f6-5465-4eb1-8fb3-6b4710f8afc8)

# EVENTS AND FUNCTIONS

![image](https://github.com/user-attachments/assets/b455c5a2-dfe1-4e1d-a2f0-ea4a646576cc)

## Stop Alert
Function to call cancel the alert for all targets of this alert manager. This will cause them to exit from their "Alert" state machine definition and return to their previous behavior.

## Start Alert
Begins the alert for all the targets of this alert manager. This will push each NPC's "Alert" state machine definition and pause their current behavior to swap to Alert behavior.

# VARIABLES

## Targets
An array of NPCs that this alert manager will target when starting and stopping the alert.

## AutoDestroy
If true, this AlertManager will automatically destroy itself once all target NPCs have naturally quit their "Alert" state machine definitions.

## StartOnBeginPlay
If true, will start the alert immediately on spawn. If set to false, you will need to start the alert manually via a call to **Start Alert**