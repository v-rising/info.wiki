Type: ProjectM.Behaviours.Float_LessThanInstantAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Value
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Register
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010457C0
		Ram Offset 0x1810463c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: register
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x01045710
		Ram Offset 0x181046310
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x01045840
		Ram Offset 0x181046440
		Virtual Method Slot: 5
