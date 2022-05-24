Type: ProjectM.CreateGameplayEventAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		ProjectM.ICreateGameplayEvent

	Field: EventId
		Type: ProjectM.GameplayEventId_Editor
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_GameplayEventId:
		Accessibility: Public
		Return Type: ProjectM.GameplayEventId_Editor
		File Offset 0x00D4CE10
		Ram Offset 0x180d4da10
		Virtual Method Slot: 6

	Method: set_GameplayEventId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D43650
		Ram Offset 0x180d44250
		Virtual Method Slot: 7

		Parameter 0:
			Name: value
			Type: ProjectM.GameplayEventId_Editor
			Default Value: 
	Method: GetHeaderName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A27900
		Ram Offset 0x184a28500
		Virtual Method Slot: 8

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
