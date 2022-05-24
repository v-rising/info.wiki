Type: ProjectM.Behaviours.RandomDoubleToBlackboard:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IInitializableBehaviourTreeNode

	Field: MinInclusive
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MaxExclusive
		Type: System.Double
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Register
		Type: ProjectM.Behaviours.SharedField`1<System.Double>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x024658F0
		Ram Offset 0x182466af0
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 