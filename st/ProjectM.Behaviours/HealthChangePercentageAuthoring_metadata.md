Type: ProjectM.Behaviours.HealthChangePercentageAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Amount
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CE8C20
		Ram Offset 0x180ce9820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: amount
			Type: System.Single
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00CE8BE0
		Ram Offset 0x180ce97e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00CE8C80
		Ram Offset 0x180ce9880
		Virtual Method Slot: 5
