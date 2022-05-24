Type: ProjectM.Behaviours.Int_EqualsMonitorAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Register
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Value
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Invert
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CEA670
		Ram Offset 0x180ceb270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: register
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: invert
			Type: System.Boolean
			Default Value: False
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00CEA590
		Ram Offset 0x180ceb190
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00CEA700
		Ram Offset 0x180ceb300
		Virtual Method Slot: 5
