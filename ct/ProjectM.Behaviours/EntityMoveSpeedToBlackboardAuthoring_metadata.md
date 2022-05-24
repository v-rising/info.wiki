Type: ProjectM.Behaviours.EntityMoveSpeedToBlackboardAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Register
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
		File Offset 0x02839A90
		Ram Offset 0x18283ac90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: register
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: outRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x028399A0
		Ram Offset 0x18283aba0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x02839B10
		Ram Offset 0x18283ad10
		Virtual Method Slot: 5
