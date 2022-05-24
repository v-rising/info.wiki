Type: ProjectM.Behaviours.RandomFloatToBlackboardAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: MinInclusive
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MaxExclusive
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: Register
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02465AA0
		Ram Offset 0x182466ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: minInclusive
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: maxExclusive
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: register
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x024659E0
		Ram Offset 0x182466be0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x02465B30
		Ram Offset 0x182466d30
		Virtual Method Slot: 5
