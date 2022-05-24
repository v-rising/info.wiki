Type: ProjectM.Behaviours.ShouldCombatAreaRelocateMonitorAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: CombatAreaRelocateDistance
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Invert
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0246B000
		Ram Offset 0x18246c200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: combatAreaRelocateDistance
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: invert
			Type: System.Boolean
			Default Value: False
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x0246AFA0
		Ram Offset 0x18246c1a0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x014D3570
		Ram Offset 0x1814d4770
		Virtual Method Slot: 5
