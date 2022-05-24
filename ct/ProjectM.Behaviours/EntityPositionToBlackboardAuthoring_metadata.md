Type: ProjectM.Behaviours.EntityPositionToBlackboardAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: InRegister
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OutRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02839D20
		Ram Offset 0x18283af20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inRegister
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: outRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x02839C30
		Ram Offset 0x18283ae30
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x014D3610
		Ram Offset 0x1814d4810
		Virtual Method Slot: 5
