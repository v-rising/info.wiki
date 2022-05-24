Type: TutorialUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: UpdateGenericTutorialUI:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x027C8B30
		Ram Offset 0x1827c9d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tutorialObjective
			Type: ProjectM.UI.TutorialObjective
			Default Value: 
		Parameter 1:
			Name: input
			Type: ProjectM.InputFlag
			Default Value: 
	Method: CompleteTutorialObjective:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027C8A50
		Ram Offset 0x1827c9c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tutorialObjective
			Type: StunShared.UI.TutorialObjectiveType
			Default Value: 
	Method: ClearTutorialObjectives:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027C89B0
		Ram Offset 0x1827c9bb0
		Virtual Method Slot: 65535

	Method: HasCompletedTutorials:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027C8AF0
		Ram Offset 0x1827c9cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tutorialObjective
			Type: StunShared.UI.TutorialObjectiveType
			Default Value: 