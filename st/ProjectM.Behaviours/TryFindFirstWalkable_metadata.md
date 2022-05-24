Type: ProjectM.Behaviours.TryFindFirstWalkable:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IInitializableBehaviourTreeNode

	Field: StartRegister
		Type: ProjectM.Behaviours.SharedField`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: EndRegister
		Type: ProjectM.Behaviours.SharedField`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x4
		Has Default: False

	Field: MapCollisionRadiusRegister
		Type: ProjectM.Behaviours.SharedField`1<System.Single>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: OutRegister
		Type: ProjectM.Behaviours.SharedField`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0xC
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x00B6B390
		Ram Offset 0x180b6bf90
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 