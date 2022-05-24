Type: TutorialObjective_Journal


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Journal
	StunShared.UI.TutorialObjectiveType get_Type()
		return 512



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Journal
	System.Void UpdateUINextFrame()
		this.ForceUIUpdate = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Journal
	System.Void UpdateUI()

		TutorialUtilities.UpdateGenericTutorialUI(this, 0x800000) //(TutorialObjective tutorialObjective, InputFlag input)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Journal
	System.Void LateUpdate()

		if ( != 0)

		    TutorialUtilities.UpdateGenericTutorialUI(this, 0x800000) //(TutorialObjective tutorialObjective, InputFlag input)
		    this.ForceUIUpdate = False
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialObjective_Journal
	System.Void .ctor()

		base..ctor()
		return


