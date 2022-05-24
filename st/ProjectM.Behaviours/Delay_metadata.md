Type: ProjectM.Behaviours.Delay:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IInitializableBehaviourTreeNode
		ProjectM.Behaviours.ITickableBehaviourTreeNode

	Field: MinTime
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MaxTime
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ElapsedRegister
		Type: ProjectM.Behaviours.PrivateField`1<System.Single>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: DurationRegister
		Type: ProjectM.Behaviours.PrivateField`1<System.Single>
		Offset in Defining Type: 0xC
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x0103A910
		Ram Offset 0x18103b510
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
		File Offset 0x0103AA00
		Ram Offset 0x18103b600
		Virtual Method Slot: 5

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 