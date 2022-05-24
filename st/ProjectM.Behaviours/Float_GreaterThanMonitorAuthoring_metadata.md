Type: ProjectM.Behaviours.Float_GreaterThanMonitorAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Value
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Register
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Invert
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010455C0
		Ram Offset 0x1810461c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: register
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: invert
			Type: System.Boolean
			Default Value: False
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x010454E0
		Ram Offset 0x1810460e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x000CA5D0
		Ram Offset 0x1800cb1d0
		Virtual Method Slot: 5
