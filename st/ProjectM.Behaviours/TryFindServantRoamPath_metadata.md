Type: ProjectM.Behaviours.TryFindServantRoamPath:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IInitializableBehaviourTreeNode
		ProjectM.Behaviours.ITickableBehaviourTreeNode
		ProjectM.Behaviours.IAbortableBehaviourTreeNode

	Static Field: RANGE
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10

	Static Field: POS_OFFSET_MAGNITUDE
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1.2

	Field: OutPosition
		Type: ProjectM.Behaviours.SharedField`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: OutPathRequestEntityRegister
		Type: ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x4
		Has Default: False

	Field: PreviousCastleFloorEntity
		Type: ProjectM.Behaviours.PrivateField`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x00B6BA30
		Ram Offset 0x180b6c630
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
		File Offset 0x00B6BF50
		Ram Offset 0x180b6cb50
		Virtual Method Slot: 5

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
	Method: Abort:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00B6B790
		Ram Offset 0x180b6c390
		Virtual Method Slot: 6

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
	Method: FindValidCastleFloorEntities:
		Accessibility: Private
		Return Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
		File Offset 0x00B6B7A0
		Ram Offset 0x180b6c3a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coffinCastleHeartEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 2:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
	Method: IsValidAndSameCastle:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00B6BE40
		Ram Offset 0x180b6ca40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: castleFloorEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: coffinCastleHeartEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 3:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 