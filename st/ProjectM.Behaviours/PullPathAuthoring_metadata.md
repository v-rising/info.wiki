Type: ProjectM.Behaviours.PullPathAuthoring:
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
		File Offset 0x00CF7EA0
		Ram Offset 0x180cf8aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pathRequestEntityRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00CF7E10
		Ram Offset 0x180cf8a10
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00CF7F00
		Ram Offset 0x180cf8b00
		Virtual Method Slot: 5
