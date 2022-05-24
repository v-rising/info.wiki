Type: ProjectM.Behaviours.PositionInPathfindingLineOfSightInstantAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: IgnoreSize
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PositionRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CF5FC0
		Ram Offset 0x180cf6bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ignoreSize
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: positionRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00CF5F10
		Ram Offset 0x180cf6b10
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00CF6030
		Ram Offset 0x180cf6c30
		Virtual Method Slot: 5
