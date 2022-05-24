Type: ProjectM.Behaviours.RandomDoubleToBlackboardAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: MinInclusive
		Type: System.Double
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MaxExclusive
		Type: System.Double
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Register
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02465860
		Ram Offset 0x182466a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: minInclusive
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: maxExclusive
			Type: System.Double
			Default Value: 
		Parameter 2:
			Name: register
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x024657A0
		Ram Offset 0x1824669a0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x014D3660
		Ram Offset 0x1814d4860
		Virtual Method Slot: 5
