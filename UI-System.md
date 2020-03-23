each UI element will need these elements (the text being displayed and the quest log / button)

**1.0 TRD**

The UI system needs to be able to display the quest text to the player as well as update the quest log when the player has their objective given to them, this system should also be responsible for prompting the player that they can interact with NPCs / objects.

**2.0 TDD**

This system will accomplish this by accessing the list of quests from an NPC and giving the first or next quest to the player when they are interacted with, this will in turn update the UI elements responsible for tracking the information that the quest is giving in the form of text.

**3.0 UMLs**

![PlayerHUD UML](https://github.com/Mitoridori/JGRS-VGDPORT/blob/master/Images/PlayerHUDUML.PNG "PlayerHUD UML")
![QuestUI UML](https://github.com/Mitoridori/JGRS-VGDPORT/blob/master/Images/QuestUIUML.PNG "QuestUI UML")
![UPlayerOverview UML](https://github.com/Mitoridori/JGRS-VGDPORT/blob/master/Images/UPlayerWidgetOverview.PNG "UPlayerOverview UML")