Type: ProjectM.Behaviours.Bool_Set:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IInitializableBehaviourTreeNode

	Field: Value
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Register
		Type: ProjectM.Behaviours.SharedField`1<System.Boolean>
		Offset in Defining Type: 0x4
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x02833190
		Ram Offset 0x182834390
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 