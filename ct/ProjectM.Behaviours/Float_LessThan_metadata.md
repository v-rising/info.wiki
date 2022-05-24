Type: ProjectM.Behaviours.Float_LessThan:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IBehaviourTreeCondition

	Field: Value
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Register
		Type: ProjectM.Behaviours.SharedField`1<System.Single>
		Offset in Defining Type: 0x4
		Has Default: False

	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02842CA0
		Ram Offset 0x182843ea0
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 