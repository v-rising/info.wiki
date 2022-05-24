Type: TutorialObjective_Ability


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Ability
	StunShared.UI.TutorialObjectiveType get_Type()
		return 0x800



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Ability
	System.Void UpdateUINextFrame()
		this.ForceUIUpdate = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Ability
	System.Void UpdateUI()

		TutorialUtilities.UpdateGenericTutorialUI(this, 0x10000000000000) //(TutorialObjective tutorialObjective, InputFlag input)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Ability
	System.Void LateUpdate()

		if ( != 0)

		    TutorialUtilities.UpdateGenericTutorialUI(this, 0x10000000000000) //(TutorialObjective tutorialObjective, InputFlag input)
		    this.ForceUIUpdate = False
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Ability
	System.Void .ctor()

		base..ctor()
		return


