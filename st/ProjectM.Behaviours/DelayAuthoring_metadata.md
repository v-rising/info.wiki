Type: ProjectM.Behaviours.DelayAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: MinTime
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MaxTime
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0103A3D0
		Ram Offset 0x18103afd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: minTime
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: maxTime
			Type: System.Single
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x0103A280
		Ram Offset 0x18103ae80
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x0103A440
		Ram Offset 0x18103b040
		Virtual Method Slot: 5
