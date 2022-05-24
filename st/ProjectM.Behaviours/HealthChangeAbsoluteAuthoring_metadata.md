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
		File Offset 0x00CE8A40
		Ram Offset 0x180ce9640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: amount
			Type: System.Int32
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00CE8A00
		Ram Offset 0x180ce9600
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00CE8AA0
		Ram Offset 0x180ce96a0
		Virtual Method Slot: 5
