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
		File Offset 0x00CFD9F0
		Ram Offset 0x180cfe5f0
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
		File Offset 0x00CFD990
		Ram Offset 0x180cfe590
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x000CA5E0
		Ram Offset 0x1800cb1e0
		Virtual Method Slot: 5
