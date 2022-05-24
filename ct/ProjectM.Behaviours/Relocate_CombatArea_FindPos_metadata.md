Type: ProjectM.Behaviours.Relocate_CombatArea_FindPos:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IInitializableBehaviourTreeNode

	Field: CombatAreaDistance
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MinAngle
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: HomePosRegister
		Type: ProjectM.Behaviours.SharedField`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: TargetEntityRegister
		Type: ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity>
		Offset in Defining Type: 0xC
		Has Default: False

	Field: OutRegister
		Type: ProjectM.Behaviours.SharedField`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x024669C0
		Ram Offset 0x182467bc0
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 