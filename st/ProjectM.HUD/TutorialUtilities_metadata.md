Type: TutorialUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: UpdateGenericTutorialUI:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00FCC390
		Ram Offset 0x180fccf90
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
		File Offset 0x00FCC2B0
		Ram Offset 0x180fcceb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tutorialObjective
			Type: StunShared.UI.TutorialObjectiveType
			Default Value: 
	Method: ClearTutorialObjectives:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FCC210
		Ram Offset 0x180fcce10
		Virtual Method Slot: 65535

	Method: HasCompletedTutorials:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FCC350
		Ram Offset 0x180fccf50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tutorialObjective
			Type: StunShared.UI.TutorialObjectiveType
			Default Value: 