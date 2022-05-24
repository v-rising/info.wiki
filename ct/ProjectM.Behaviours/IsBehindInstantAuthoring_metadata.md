Type: ProjectM.Behaviours.IsBehindInstantAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Position0Register
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Position1Register
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Direction1Register
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02458840
		Ram Offset 0x182459a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position0Register
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: position1Register
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: direction1Register
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x02458730
		Ram Offset 0x182459930
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00DB4250
		Ram Offset 0x180db5450
		Virtual Method Slot: 5
