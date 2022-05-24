Type: ProjectM.Behaviours.RandomIntToBlackboardAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: MinInclusive
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MaxExclusive
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: Register
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CF86B0
		Ram Offset 0x180cf92b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: minInclusive
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: maxExclusive
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: register
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00CF85F0
		Ram Offset 0x180cf91f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00CF8730
		Ram Offset 0x180cf9330
		Virtual Method Slot: 5
