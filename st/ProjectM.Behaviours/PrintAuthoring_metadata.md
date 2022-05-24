Type: ProjectM.Behaviours.PrintAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Message
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CF64E0
		Ram Offset 0x180cf70e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: Unity.Collections.FixedString64
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00CF6480
		Ram Offset 0x180cf7080
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00CF6550
		Ram Offset 0x180cf7150
		Virtual Method Slot: 5
