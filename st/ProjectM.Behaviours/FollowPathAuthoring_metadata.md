Type: ProjectM.Behaviours.FollowPathAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: PathRequestEntityRegister
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01046190
		Ram Offset 0x181046d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pathRequestEntityRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x010460D0
		Ram Offset 0x181046cd0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x010461F0
		Ram Offset 0x181046df0
		Virtual Method Slot: 5
