Type: TutorialObjective_JumpDown2


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_JumpDown2
	StunShared.UI.TutorialObjectiveType get_Type()
		return 8



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_JumpDown2
	System.Void UpdateUINextFrame()
		this.ForceUIUpdate = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_JumpDown2
	System.Void UpdateUI()
		System.Int32 16 = 16

		TutorialUtilities.UpdateGenericTutorialUI(this, 16) //(TutorialObjective tutorialObjective, InputFlag input)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_JumpDown2
	System.Void LateUpdate()

		if ( != 0)
		    System.Int32 16 = 16

		    TutorialUtilities.UpdateGenericTutorialUI(this, 16) //(TutorialObjective tutorialObjective, InputFlag input)
		    this.ForceUIUpdate = False
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_JumpDown2
	System.Void .ctor()

		base..ctor()
		return


