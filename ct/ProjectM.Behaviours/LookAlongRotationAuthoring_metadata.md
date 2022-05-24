Type: ProjectM.Behaviours.LookAlongRotationAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: SucceedOnCompletion
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Register
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0245D700
		Ram Offset 0x18245e900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: succeedOnCompletion
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: register
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x0245D650
		Ram Offset 0x18245e850
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x0245D770
		Ram Offset 0x18245e970
		Virtual Method Slot: 5
