Type: ProjectM.Behaviours.PatrolApproachPositionAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: SeekedDistance
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PositionRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024626B0
		Ram Offset 0x1824638b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: seekedDistance
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: positionRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x02462580
		Ram Offset 0x182463780
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x02462730
		Ram Offset 0x182463930
		Virtual Method Slot: 5
