Type: ProjectM.Behaviours.ApproachEntityAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: TargetMinDistance
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: TargetMaxDistance
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: EntityRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: TargetGoalDistance
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SucceedOnTargetReached
		Type: System.Boolean
		Offset in Defining Type: 0x34
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EA6D20
		Ram Offset 0x180ea7920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetMinDistance
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: targetMaxDistance
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: entityRegister
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: targetGoalDistance
			Type: System.Single
			Default Value: 0
		Parameter 4:
			Name: succeedOnTargetReached
			Type: System.Boolean
			Default Value: True
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00EA6C30
		Ram Offset 0x180ea7830
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x000CA730
		Ram Offset 0x1800cb330
		Virtual Method Slot: 5
