Type: TutorialObjective_Crafting


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Crafting
	StunShared.UI.TutorialObjectiveType get_Type()
		return 32



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Crafting
	System.Void UpdateUINextFrame()
		this.ForceUIUpdate = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Crafting
	System.Void UpdateUI()

		TutorialUtilities.UpdateGenericTutorialUI(this, 0x400000000) //(TutorialObjective tutorialObjective, InputFlag input)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Crafting
	System.Void LateUpdate()

		if ( != 0)

		    TutorialUtilities.UpdateGenericTutorialUI(this, 0x400000000) //(TutorialObjective tutorialObjective, InputFlag input)
		    this.ForceUIUpdate = False
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Crafting
	System.Void .ctor()

		base..ctor()
		return


