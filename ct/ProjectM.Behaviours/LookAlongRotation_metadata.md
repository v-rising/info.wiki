Type: ProjectM.Behaviours.LookAlongRotation:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IInitializableBehaviourTreeNode
		ProjectM.Behaviours.ITickableBehaviourTreeNode

	Field: SucceedOnCompletion
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Register
		Type: ProjectM.Behaviours.SharedField`1<Unity.Mathematics.quaternion>
		Offset in Defining Type: 0x4
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x0245D780
		Ram Offset 0x18245e980
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
	Method: Tick:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x0245D7A0
		Ram Offset 0x18245e9a0
		Virtual Method Slot: 5

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 