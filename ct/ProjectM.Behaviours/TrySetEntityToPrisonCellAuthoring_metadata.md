Type: ProjectM.Behaviours.TrySetEntityToPrisonCellAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: OutRegister
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02281D00
		Ram Offset 0x182282f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: outRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x02281C70
		Ram Offset 0x182282e70
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x02281D60
		Ram Offset 0x182282f60
		Virtual Method Slot: 5
