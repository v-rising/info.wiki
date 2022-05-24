Type: ProjectM.Behaviours.FindFleeDistance:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IInitializableBehaviourTreeNode

	Field: MinDistance
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MaxDistance
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: AvoidPos
		Type: ProjectM.Behaviours.SharedField`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: OutRegister
		Type: ProjectM.Behaviours.SharedField`1<System.Single>
		Offset in Defining Type: 0xC
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x01040A00
		Ram Offset 0x181041600
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 