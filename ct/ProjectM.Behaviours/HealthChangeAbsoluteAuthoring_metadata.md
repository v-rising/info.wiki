Type: ProjectM.Behaviours.HealthChangeAbsoluteAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Amount
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02456150
		Ram Offset 0x182457350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: amount
			Type: System.Int32
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x02456110
		Ram Offset 0x182457310
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x024561B0
		Ram Offset 0x1824573b0
		Virtual Method Slot: 5
