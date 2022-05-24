Type: ProjectM.Behaviours.PositionInLineOfSightMonitorAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: PositionRegister
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Invert
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CF5D50
		Ram Offset 0x180cf6950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: positionRegister
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: invert
			Type: System.Boolean
			Default Value: False
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00CF5CA0
		Ram Offset 0x180cf68a0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x000CA610
		Ram Offset 0x1800cb210
		Virtual Method Slot: 5
