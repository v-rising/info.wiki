Type: TutorialObjective_JumpDown


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_JumpDown
	StunShared.UI.TutorialObjectiveType get_Type()
		return 4



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_JumpDown
	System.Void UpdateUINextFrame()
		this.ForceUIUpdate = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_JumpDown
	System.Void UpdateUI()
		System.Int32 16 = 16

		TutorialUtilities.UpdateGenericTutorialUI(this, 16) //(TutorialObjective tutorialObjective, InputFlag input)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_JumpDown
	System.Void LateUpdate()

		if ( != 0)
		    System.Int32 16 = 16

		    TutorialUtilities.UpdateGenericTutorialUI(this, 16) //(TutorialObjective tutorialObjective, InputFlag input)
		    this.ForceUIUpdate = False
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_JumpDown
	System.Void .ctor()

		base..ctor()
		return


