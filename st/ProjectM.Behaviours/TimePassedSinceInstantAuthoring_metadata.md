Type: ProjectM.Behaviours.TimePassedSinceInstantAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: TimeInSeconds
		Type: System.Double
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Register
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00B6A770
		Ram Offset 0x180b6b370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeInSeconds
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: register
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00B6A6B0
		Ram Offset 0x180b6b2b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00B6A7F0
		Ram Offset 0x180b6b3f0
		Virtual Method Slot: 5
