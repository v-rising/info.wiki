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
		File Offset 0x00CEC010
		Ram Offset 0x180cecc10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: ProjectM.FollowMode
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00CEBFD0
		Ram Offset 0x180cecbd0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00CEC070
		Ram Offset 0x180cecc70
		Virtual Method Slot: 5
