Type: ProjectM.Behaviours.LookAtEntityAuthoring:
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
		File Offset 0x0245DCF0
		Ram Offset 0x18245eef0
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
		File Offset 0x0245DC40
		Ram Offset 0x18245ee40
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x014D37D0
		Ram Offset 0x1814d49d0
		Virtual Method Slot: 5
