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
		File Offset 0x0246AEE0
		Ram Offset 0x18246c0e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: combatAreaRelocateDistance
			Type: System.Single
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x0246AEA0
		Ram Offset 0x18246c0a0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00DAD550
		Ram Offset 0x180dae750
		Virtual Method Slot: 5
