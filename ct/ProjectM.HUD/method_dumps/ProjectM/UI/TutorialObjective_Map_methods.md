Type: TutorialObjective_Map


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Map
	StunShared.UI.TutorialObjectiveType get_Type()
		return 16



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Map
	System.Void UpdateUINextFrame()
		this.ForceUIUpdate = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Map
	System.Void UpdateUI()

		TutorialUtilities.UpdateGenericTutorialUI(this, 0x400000000000) //(TutorialObjective tutorialObjective, InputFlag input)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Map
	System.Void LateUpdate()

		if ( != 0)

		    TutorialUtilities.UpdateGenericTutorialUI(this, 0x400000000000) //(TutorialObjective tutorialObjective, InputFlag input)
		    this.ForceUIUpdate = False
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Map
	System.Void .ctor()

		base..ctor()
		return


