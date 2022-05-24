Type: ProjectM.Behaviours.TimePassedSinceBlackboard:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IBehaviourTreeCondition

	Field: TimeInSecondsRegister
		Type: ProjectM.Behaviours.SharedField`1<System.Double>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TimeStampRegister
		Type: ProjectM.Behaviours.SharedField`1<System.Double>
		Offset in Defining Type: 0x4
		Has Default: False

	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00B6A620
		Ram Offset 0x180b6b220
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 