Type: ProjectM.Behaviours.Float_AddAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: In0Register
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: In1Register
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ResultRegister
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02842430
		Ram Offset 0x182843630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: in0Register
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: in1Register
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: resultRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x02842320
		Ram Offset 0x182843520
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x028424D0
		Ram Offset 0x1828436d0
		Virtual Method Slot: 5
