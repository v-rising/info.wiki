Type: ProjectM.Behaviours.LookAlongSpawnRotationAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: SucceedOnCompletion
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0245D9D0
		Ram Offset 0x18245ebd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: succeedOnCompletion
			Type: System.Boolean
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x0245D990
		Ram Offset 0x18245eb90
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x0245DA30
		Ram Offset 0x18245ec30
		Virtual Method Slot: 5
