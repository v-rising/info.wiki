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
		File Offset 0x00E1E1A0
		Ram Offset 0x180e1f3a0
		Virtual Method Slot: 6

	Method: set_GameplayEventId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02489690
		Ram Offset 0x18248a890
		Virtual Method Slot: 7

		Parameter 0:
			Name: value
			Type: ProjectM.GameplayEventId_Editor
			Default Value: 
	Method: GetHeaderName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02489660
		Ram Offset 0x18248a860
		Virtual Method Slot: 8

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
