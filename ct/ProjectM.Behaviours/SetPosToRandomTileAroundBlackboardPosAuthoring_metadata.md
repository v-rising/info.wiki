Type: ProjectM.Behaviours.SetPosToRandomTileAroundBlackboardPosAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: MinRadius
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MaxRadius
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: InRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: OutRegister
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0246ACC0
		Ram Offset 0x18246bec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: minRadius
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: maxRadius
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: inRegister
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: outRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x0246ABC0
		Ram Offset 0x18246bdc0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x0246AD60
		Ram Offset 0x18246bf60
		Virtual Method Slot: 5
