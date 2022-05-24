Type: ProjectM.Behaviours.TrySetEntityToHighestPrioAggroTargetInRangeAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Range
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Register
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00B6CB40
		Ram Offset 0x180b6d740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: range
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: register
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00B6CA90
		Ram Offset 0x180b6d690
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00B6CBC0
		Ram Offset 0x180b6d7c0
		Virtual Method Slot: 5
