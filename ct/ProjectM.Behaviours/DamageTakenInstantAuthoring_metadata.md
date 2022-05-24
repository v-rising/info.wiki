Type: ProjectM.Behaviours.DamageTakenInstantAuthoring:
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

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02836CE0
		Ram Offset 0x182837ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: amountRegister
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: sourceRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x02836B80
		Ram Offset 0x182837d80
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00DAF960
		Ram Offset 0x180db0b60
		Virtual Method Slot: 5
