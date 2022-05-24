Type: ProjectM.Behaviours.TimePassedSinceBlackboardInstantAuthoring:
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

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0227EE00
		Ram Offset 0x182280000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeInSecondsRegister
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: timeStampRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x0227ED30
		Ram Offset 0x18227ff30
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x0227EE80
		Ram Offset 0x182280080
		Virtual Method Slot: 5
