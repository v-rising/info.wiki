Type: ProjectM.Behaviours.ShouldCombatAreaRelocateInstantAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: CombatAreaRelocateDistance
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CFD8C0
		Ram Offset 0x180cfe4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: combatAreaRelocateDistance
			Type: System.Single
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00CFD880
		Ram Offset 0x180cfe480
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00CFD920
		Ram Offset 0x180cfe520
		Virtual Method Slot: 5
