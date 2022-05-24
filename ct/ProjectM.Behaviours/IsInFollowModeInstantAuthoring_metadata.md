Type: ProjectM.Behaviours.IsInFollowModeInstantAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Mode
		Type: ProjectM.FollowMode
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02459670
		Ram Offset 0x18245a870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: ProjectM.FollowMode
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x02459630
		Ram Offset 0x18245a830
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00F0CBA0
		Ram Offset 0x180f0dda0
		Virtual Method Slot: 5
