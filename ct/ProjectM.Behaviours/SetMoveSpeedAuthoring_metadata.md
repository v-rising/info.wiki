Type: ProjectM.Behaviours.SetMoveSpeedAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Speed
		Type: ProjectM.AiMoveSpeed
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0246A6D0
		Ram Offset 0x18246b8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: speed
			Type: ProjectM.AiMoveSpeed
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x0246A690
		Ram Offset 0x18246b890
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x0246A730
		Ram Offset 0x18246b930
		Virtual Method Slot: 5
