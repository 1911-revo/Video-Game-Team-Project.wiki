## Mission Data:
Mission data is stored in a scriptable object. It is used in the mission selection screen to control mission selection logic, as well as storing the text and sprite that is shown to the player after selecting a mission.

<img width="1096" height="662" alt="MissionData" src="https://github.com/user-attachments/assets/3406a907-fc2b-4092-a185-d2213149d918" />

### Mission ID
This is the ID of the mission, used in saving mission data, can theoretically be anything, but special characters haven't been tested and may break saving/loading.

### Scene Name
This is the scene to load after the mission information screen, and will be loaded asynchronously as the mission information is displayed to the player.

### Mission Text
Used as the mission title in the mission selection screen, try and keep it short as currently text wrapping isnt supported by mission selection buttons.

### Lore
This is the text typed out as mission information while the main scene loads. This should contain story information or specific mission information, informing the player on what they need to do.

### Sprite
This sprite is displayed on the mission information screen.

### Prerequsites
This is a list of other mission data objects. When all of the objects in this list are marked as completed, the mission will be selectable by the player. If the missions in the list have not been completed, the mission will be greyed out, and not selectable.


## Dialogue:
There are two important scriptable objects that control the dialogue system. The first of which is a dialogue-tree, which is just a list of dialogue-nodes, which contain most of the important dialogue information.

<img width="1076" height="1232" alt="Dialogue" src="https://github.com/user-attachments/assets/c99d56f7-c402-4465-a4cf-b3668c4a0f3e" />

### Nodes
This is a list of DialogueNodes. The nodes contain individual bits of text that get typed out onto the textbox. 

### Node ID
The ID of that specific node, name them something reasonable as node IDs are used to dialogue flow.

### Text
This is the text that will display in the textbox. There are several effects that can be stacked on text to make it more interesting. Text effects will start with the "*" character, and several are listed below:

- *#RRGGBB(text) can change the colour of the text to a hex value.
- *SHAKE(text) will make the text within the backets shake.
- *CHANGE((text 1),(text 2)) will change text 1 to text 2 after all the text is written.

As mentioned before, these effects can be stacked. For example, "\*#FF0000(\*SHAKE(hello world))" will display "hello world" as shaking, coloured text.

### Choices
Every node has a list of "choices". These choice nodes are used to control which dialogue node to branch to.

#### Choice Text
This is the text displayed as the specified choice on screen that the player can click.

#### Target Node ID
This is the ID of the node to write out next if that choice is selected.

### Next Node ID
If a node has no choices, this optional field can be used to move on to another dialogue node upon the player pressing enter. A valid node ID should be entered here.

### Value When Reached
Throughout the game, different dialogue options will affect how effective the resistance can be, and will affect the final ending of the game. This field should contain an int, and can be negative. Helpful interactions are positive and negative actions should have negative values. Upon completing a level, this value will be added to the overall game's total "resistance value", the idea being that actions you make across levels will be summed together to see if you helped the resistance or not.

### Start Node ID
This should point to the first dialogue node you wish to start with.

### Repeat Start Node ID
Optional field that can point to a different node for if the player triggers this dialogue tree again.

### Use Repeat Dialogue
Bool, check if you wish for the text to be different if the player triggers this dialogue tree again.
