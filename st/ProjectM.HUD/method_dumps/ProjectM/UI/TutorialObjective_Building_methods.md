Type: TutorialObjective_Building


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Building
	StunShared.UI.TutorialObjectiveType get_Type()
		return 64



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Building
	System.Void UpdateUINextFrame()
		this.ForceUIUpdate = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Building
	System.Void UpdateUI()

		TutorialUtilities.UpdateGenericTutorialUI(this, 0x800000000) //(TutorialObjective tutorialObjective, InputFlag input)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Building
	System.Void LateUpdate()

		if ( != 0)

		    TutorialUtilities.UpdateGenericTutorialUI(this, 0x800000000) //(TutorialObjective tutorialObjective, InputFlag input)
		    this.ForceUIUpdate = False
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Building
	System.Void .ctor()

		base..ctor()
		return


