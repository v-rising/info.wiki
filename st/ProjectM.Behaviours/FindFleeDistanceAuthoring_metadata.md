Type: ProjectM.Behaviours.FindFleeDistanceAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: MinDistance
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MaxDistance
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: AvoidPos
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
		File Offset 0x01040950
		Ram Offset 0x181041550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: minDistance
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: maxDistance
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: avoidPos
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: outRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x01040830
		Ram Offset 0x181041430
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x010409F0
		Ram Offset 0x1810415f0
		Virtual Method Slot: 5
