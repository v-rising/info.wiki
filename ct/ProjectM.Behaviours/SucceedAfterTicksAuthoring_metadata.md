Type: ProjectM.Behaviours.SucceedAfterTicksAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Ticks
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0227E8C0
		Ram Offset 0x18227fac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ticks
			Type: System.Int32
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x0227E7F0
		Ram Offset 0x18227f9f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x0227E920
		Ram Offset 0x18227fb20
		Virtual Method Slot: 5
