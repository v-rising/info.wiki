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
		File Offset 0x00CFD0B0
		Ram Offset 0x180cfdcb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: speed
			Type: ProjectM.AiMoveSpeed
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00CFD070
		Ram Offset 0x180cfdc70
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00CFD110
		Ram Offset 0x180cfdd10
		Virtual Method Slot: 5
