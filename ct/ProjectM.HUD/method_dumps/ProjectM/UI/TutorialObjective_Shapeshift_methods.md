Type: TutorialObjective_Shapeshift


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Shapeshift
	StunShared.UI.TutorialObjectiveType get_Type()
		return 128



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Shapeshift
	System.Void UpdateUINextFrame()
		this.ForceUIUpdate = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Shapeshift
	System.Void UpdateUI()

		TutorialUtilities.UpdateGenericTutorialUI(this, 0x40000000000000) //(TutorialObjective tutorialObjective, InputFlag input)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Shapeshift
	System.Void LateUpdate()

		if ( != 0)

		    TutorialUtilities.UpdateGenericTutorialUI(this, 0x40000000000000) //(TutorialObjective tutorialObjective, InputFlag input)
		    this.ForceUIUpdate = False
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Shapeshift
	System.Void .ctor()

		base..ctor()
		return


