Type: ProjectM.Behaviours.DamageTakenMonitorAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: AmountRegister
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SourceRegister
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
		File Offset 0x01039CC0
		Ram Offset 0x18103a8c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: amountRegister
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: sourceRegister
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: invert
			Type: System.Boolean
			Default Value: False
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x01039B30
		Ram Offset 0x18103a730
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x01039D50
		Ram Offset 0x18103a950
		Virtual Method Slot: 5
