Type: ProjectM.Behaviours.FindPathToPositionAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: TargetPosRegister
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PathRequestEntityRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: MaxExpansionsOverride
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01041200
		Ram Offset 0x181041e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetPosRegister
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: pathRequestEntityRegister
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: maxExpansionsOverride
			Type: System.Int32
			Default Value: -1
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x01041100
		Ram Offset 0x181041d00
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x01041290
		Ram Offset 0x181041e90
		Virtual Method Slot: 5
