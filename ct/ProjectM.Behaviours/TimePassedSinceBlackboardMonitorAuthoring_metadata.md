Type: ProjectM.Behaviours.TimePassedSinceBlackboardMonitorAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: TimeInSecondsRegister
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: TimeStampRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Invert
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0227EFF0
		Ram Offset 0x1822801f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeInSecondsRegister
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: timeStampRegister
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: invert
			Type: System.Boolean
			Default Value: False
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x0227EEF0
		Ram Offset 0x1822800f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x0227F080
		Ram Offset 0x182280280
		Virtual Method Slot: 5
