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
		File Offset 0x02463380
		Ram Offset 0x182464580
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
		File Offset 0x024632D0
		Ram Offset 0x1824644d0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00DAD6D0
		Ram Offset 0x180dae8d0
		Virtual Method Slot: 5
