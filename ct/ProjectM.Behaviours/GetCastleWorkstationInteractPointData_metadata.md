Type: ProjectM.Behaviours.GetCastleWorkstationInteractPointData:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IInitializableBehaviourTreeNode

	Field: WorkstationEntityRegister
		Type: ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: PositionRegister
		Type: ProjectM.Behaviours.SharedField`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x4
		Has Default: False

	Field: RotationRegister
		Type: ProjectM.Behaviours.SharedField`1<Unity.Mathematics.quaternion>
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x02454D00
		Ram Offset 0x182455f00
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 