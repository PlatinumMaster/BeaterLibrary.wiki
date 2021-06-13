The NARC containing these files can be found:
* Black and White: 
* Black 2 and White 2: /a/1/2/6

## Interactables
| Field Name       | Description                                                                            | Data Type      |
|------------------|----------------------------------------------------------------------------------------|----------------|
| Script ID        | The script ID that, when interacted with, this interactable will execute.              | unsigned short |
| Condition        | The condition needed for this interactable to allow interactions.                      | unsigned short |
| Interactibility  | The sides which the interactable can be interacted with.                               | unsigned short |
| RailSystem Index | The index of the interactable in the context of RailSystem, the 3D permissions system. | unsigned short |
| X                | The world X position of the interactable.                                              | unsigned int   |
| Y                | The world Y position of the interactable.                                              | unsigned int   |
| Z                | The world Z position of the interactable.                                              | signed int     |


## NPCs
| Field Name           | Description                                                                     | Data Type      |
|----------------------|---------------------------------------------------------------------------------|----------------|
| ID                   | The ID that will be used to reference the NPC in game.                          | unsigned short |
| Model ID             | The ID of the sprite to use for the NPC in game.                                | unsigned short |
| Movement Permissions | The default movement behavior of the NPC in game.                               | unsigned short |
| Type                 | The type of NPC to be spawned.                                                  | unsigned short |
| Spawn Flag           | The flag which can be used to control the NPC's presence in game.               | unsigned short |
| Script ID            | The script which the NPC will use when interacted with in game.                 | unsigned short |
| Face Direction       | The default direction that the NPC will look before they start their movement.  | unsigned short |
| Sight Range          | How far the NPC can see, in game units.                                         | unsigned short |
| Unknown              | The purpose of this field has yet to be discovered.                             | unsigned short |
| Unknown 2            | The purpose of this field has yet to be discovered.                             | unsigned short |
| Traversal Width      | How far the NPC will travel from left to right, in game units.                  | unsigned short |
| Traversal Height     | How far the NPC will travel up and down, in game units.                         | unsigned short |
| Starting X           | I can't describe this at the moment.                                            | unsigned short |
| Starting Y           | I can't describe this at the moment.                                            | unsigned short |
| X                    | The world X position of the NPC.                                                | unsigned short |
| Y                    | The world Y position of the NPC.                                                | unsigned short |
| Unknown 3            | The purpose of this field has yet to be discovered.                             | unsigned short |
| Z                    | The world Z position of this NPC.                                               | signed short   |

## Warp
| Field Name        | Description                                                 | Data Type      |
|-------------------|-------------------------------------------------------------|----------------|
| Target Zone       | The map header where this warp will teleport you to.        | unsigned short |
| Target Warp       | The warp where you will be teleported to.                   | unsigned short |
| Contact Direction | The direction you need to interact with the warp.           | unsigned byte  |
| Transition Type   | The transition that will be played when warping.            | unsigned byte  |
| Coordinate Type   | The type of coordinates you will be passing in.             | unsigned short |
| X                 | The world X position of the warp.                           | unsigned short |
| Z                 | The world Z position of the warp.                           | signed short   |
| Y                 | The world Y position of the warp.                           | unsigned short |
| Width             | The width of the warp zone, in game units.                  | unsigned short |
| Height            | The height of the warp zone, in game units.                 | unsigned short |
| IsRail            | A flag that denotes if we are going into a RailSystem zone. | unsigned short |

## Trigger
| Field Name                          | Description                                                                         | Data Type      |
|-------------------------------------|-------------------------------------------------------------------------------------|----------------|
| Script ID                           | The script ID which will be used when the trigger is executed.                      | unsigned short |
| Value Needed In Variable To Execute | The value needed in the variable $variable for the trigger to successfully execute. | unsigned short |
| Variable                            | The variable that is being monitored for the value we want.                         | unsigned short |
| Unknown                             | The purpose of this field has yet to be discovered.                                 | unsigned short |
| Unknown 2                           | The purpose of this field has yet to be discovered.                                 | unsigned short |
| X                                   | The world X position of the trigger.                                                | unsigned short |
| Y                                   | The world Y position of the trigger.                                                | unsigned short |
| Z                                   | The world Z position of the trigger.                                                | signed short   |
| Width                               | The width of the trigger area.                                                      | unsigned short |
| Height                              | The height of the trigger area.                                                     | unsigned short |
| Unknown 3                           | The purpose of this field has yet to be discovered                                  | unsigned short |