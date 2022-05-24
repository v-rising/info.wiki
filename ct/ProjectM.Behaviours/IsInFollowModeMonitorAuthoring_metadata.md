Type: ProjectM.Behaviours.IsInFollowModeMonitorAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Mode
		Type: ProjectM.FollowMode
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Invert
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02459790
		Ram Offset 0x18245a990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: ProjectM.FollowMode
			Default Value: 
		Parameter 1:
			Name: invert
			Type: System.Boolean
			Default Value: False
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x02459730
		Ram Offset 0x18245a930
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00F15530
		Ram Offset 0x180f16730
		Virtual Method Slot: 5
