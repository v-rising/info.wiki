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
		File Offset 0x01039A50
		Ram Offset 0x18103a650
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
		File Offset 0x010398F0
		Ram Offset 0x18103a4f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00B11D50
		Ram Offset 0x180b12950
		Virtual Method Slot: 5
