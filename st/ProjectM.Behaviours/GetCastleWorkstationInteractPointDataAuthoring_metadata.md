Type: ProjectM.Behaviours.GetCastleWorkstationInteractPointDataAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: WorkstationEntityRegister
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PositionRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: RotationRegister
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CE7500
		Ram Offset 0x180ce8100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: workstationEntityRegister
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: positionRegister
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: rotationRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00CE73C0
		Ram Offset 0x180ce7fc0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x0023D600
		Ram Offset 0x18023e200
		Virtual Method Slot: 5
