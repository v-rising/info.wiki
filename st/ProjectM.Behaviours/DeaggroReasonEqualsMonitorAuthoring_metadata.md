Type: ProjectM.Behaviours.DeaggroReasonEqualsMonitorAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Value
		Type: ProjectM.DeaggroReason
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Invert
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0103A120
		Ram Offset 0x18103ad20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.DeaggroReason
			Default Value: 
		Parameter 1:
			Name: invert
			Type: System.Boolean
			Default Value: False
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x0103A0C0
		Ram Offset 0x18103acc0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x000CA600
		Ram Offset 0x1800cb200
		Virtual Method Slot: 5
