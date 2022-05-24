Type: TutorialObjective_RotateCamera2


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_RotateCamera2
	StunShared.UI.TutorialObjectiveType get_Type()
		return 256



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_RotateCamera2
	System.Void UpdateUINextFrame()
		this.ForceUIUpdate = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_RotateCamera2
	System.Void UpdateUI()

		TutorialUtilities.UpdateGenericTutorialUI(this, 0x200000000000) //(TutorialObjective tutorialObjective, InputFlag input)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_RotateCamera2
	System.Void LateUpdate()

		if ( != 0)

		    TutorialUtilities.UpdateGenericTutorialUI(this, 0x200000000000) //(TutorialObjective tutorialObjective, InputFlag input)
		    this.ForceUIUpdate = False
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_RotateCamera2
	System.Void .ctor()

		base..ctor()
		return


