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