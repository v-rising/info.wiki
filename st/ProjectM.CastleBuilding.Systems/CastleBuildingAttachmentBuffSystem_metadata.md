Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/<>c__DisplayClass4_0
		ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _DestroyBarrier
		Type: ProjectM.DestroyBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BDD180
		Ram Offset 0x184bddd80
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BDD250
		Ram Offset 0x184bdde50
		Virtual Method Slot: 13

	Method: ShouldApplyBuff:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04BDD600
		Ram Offset 0x184bde200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: addedEvent
			Type: ProjectM.CastleBuilding.CastleBuildingAttachmentAddedEvent
			Default Value: 
		Parameter 1:
			Name: applyBuff
			Type: ProjectM.CastleBuilding.CastleBuildingAttachmentApplyBuff
			Default Value: 
	Method: CreateBuff:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BDCCA0
		Ram Offset 0x184bdd8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: destroyCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 2:
			Name: getBuffComponentFuncs
			Type: ProjectM.BuffUtility/GetBuffComponentsFuncs
			Default Value: 
		Parameter 3:
			Name: applyBuff
			Type: ProjectM.CastleBuilding.CastleBuildingAttachmentApplyBuff
			Default Value: 
		Parameter 4:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 5:
			Name: creator
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 6:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 7:
			Name: parentEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 8:
			Name: childEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 9:
			Name: buffsPerTarget
			Type: Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity, ProjectM.CastleBuilding.CastleBuildingAttachmentActiveBuffsBuffer>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04BDCE40
		Ram Offset 0x184bdda40
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04BDD670
		Ram Offset 0x184bde270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04BDD7D0
		Ram Offset 0x184bde3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 