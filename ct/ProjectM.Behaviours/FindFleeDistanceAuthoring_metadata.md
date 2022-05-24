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
		File Offset 0x0283DB80
		Ram Offset 0x18283ed80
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
		File Offset 0x0283DA60
		Ram Offset 0x18283ec60
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x0283DC20
		Ram Offset 0x18283ee20
		Virtual Method Slot: 5
