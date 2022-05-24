Type: ProjectM.Behaviours.TimePassedSince:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IBehaviourTreeCondition

	Field: TimeInSeconds
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Register
		Type: ProjectM.Behaviours.SharedField`1<System.Double>
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00B6AA50
		Ram Offset 0x180b6b650
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 