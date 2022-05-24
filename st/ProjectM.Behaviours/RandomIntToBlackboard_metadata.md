Type: ProjectM.Behaviours.RandomIntToBlackboard:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IInitializableBehaviourTreeNode

	Field: MinInclusive
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MaxExclusive
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Register
		Type: ProjectM.Behaviours.SharedField`1<System.Int32>
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x00CF8740
		Ram Offset 0x180cf9340
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 