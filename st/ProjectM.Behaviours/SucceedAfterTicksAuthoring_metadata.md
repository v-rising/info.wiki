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
		File Offset 0x00B69DE0
		Ram Offset 0x180b6a9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ticks
			Type: System.Int32
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00B69D10
		Ram Offset 0x180b6a910
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00B69E40
		Ram Offset 0x180b6aa40
		Virtual Method Slot: 5
