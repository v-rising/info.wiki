Type: ProjectM.Behaviours.TrySetPosToValidPosAroundEntityAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Range
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: EntityRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: PosRegister
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00B6D470
		Ram Offset 0x180b6e070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: range
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: entityRegister
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: posRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00B6D370
		Ram Offset 0x180b6df70
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00B6D500
		Ram Offset 0x180b6e100
		Virtual Method Slot: 5
