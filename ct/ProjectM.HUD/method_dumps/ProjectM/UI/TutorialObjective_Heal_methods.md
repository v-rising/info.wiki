Type: TutorialObjective_Heal


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Heal
	StunShared.UI.TutorialObjectiveType get_Type()
		return 1024



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Heal
	System.Void UpdateUINextFrame()
		this.ForceUIUpdate = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Heal
	System.Void UpdateUI()

		TutorialUtilities.UpdateGenericTutorialUI(this, 0x40000000000000) //(TutorialObjective tutorialObjective, InputFlag input)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Heal
	System.Void LateUpdate()

		if ( != 0)

		    TutorialUtilities.UpdateGenericTutorialUI(this, 0x40000000000000) //(TutorialObjective tutorialObjective, InputFlag input)
		    this.ForceUIUpdate = False
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Heal
	System.Void .ctor()

		base..ctor()
		return


