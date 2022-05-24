Type: ProjectM.Behaviours.DestroyEntityIfExistsAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Register
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: FailIfDoesntExist
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02837DD0
		Ram Offset 0x182838fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: register
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: failIfDoesntExist
			Type: System.Boolean
			Default Value: False
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x02837D20
		Ram Offset 0x182838f20
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x02837E50
		Ram Offset 0x182839050
		Virtual Method Slot: 5
