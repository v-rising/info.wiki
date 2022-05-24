Type: ProjectM.Behaviours.DeaggroReasonEqualsInstantAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Value
		Type: ProjectM.DeaggroReason
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01039FF0
		Ram Offset 0x18103abf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.DeaggroReason
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x01039FB0
		Ram Offset 0x18103abb0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x0103A050
		Ram Offset 0x18103ac50
		Virtual Method Slot: 5
