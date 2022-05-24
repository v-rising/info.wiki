Type: ProjectM.Behaviours.FindPathAwayFromPositionAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: TargetDistanceRegister
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PositionRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: PathRequestEntityRegister
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01040CD0
		Ram Offset 0x1810418d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetDistanceRegister
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: positionRegister
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: pathRequestEntityRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x01040B90
		Ram Offset 0x181041790
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x01040D70
		Ram Offset 0x181041970
		Virtual Method Slot: 5
