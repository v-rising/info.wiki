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
		File Offset 0x02280510
		Ram Offset 0x182281710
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
		File Offset 0x02280A30
		Ram Offset 0x182281c30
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
		File Offset 0x02280270
		Ram Offset 0x182281470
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
		File Offset 0x02280280
		Ram Offset 0x182281480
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
		File Offset 0x02280920
		Ram Offset 0x182281b20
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