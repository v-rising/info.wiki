Type: ProjectM.Behaviours.HasFollowTargetMonitor:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.ITickableBehaviourTreeNode

	Field: Invert
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Condition
		Type: ProjectM.Behaviours.HasFollowTarget
		Offset in Defining Type: 0x1
		Has Default: False

	Method: Tick:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x00CE85E0
		Ram Offset 0x180ce91e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 