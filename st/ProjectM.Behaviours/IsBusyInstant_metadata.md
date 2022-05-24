Type: ProjectM.Behaviours.IsBusyInstant:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IInitializableBehaviourTreeNode

	Field: Condition
		Type: ProjectM.Behaviours.IsBusy
		Offset in Defining Type: 0x0
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x00CEB9E0
		Ram Offset 0x180cec5e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 