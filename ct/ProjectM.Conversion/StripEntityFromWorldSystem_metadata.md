Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/BlockingChildPointerComponents
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/RemoveableState
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/<>c__DisplayClass4_0
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/<>c__DisplayClass7_0
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/<>c__DisplayClass8_0
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEntitiesWithComponent_LambdaJob0
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEntitiesWithComponent_LambdaJob1
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob0
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob1
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_BuildRefCountMap
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemoveReferencesJob

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PublicEntityRefType
		Type: Unity.Entities.ComponentType
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>StripEntitiesWithComponent_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>StripEntitiesWithComponent_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>StripEntitiesWithComponent_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>StripEntitiesWithComponent_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>StripEmptyEntities_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>StripEmptyEntities_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>StripEmptyEntities_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>BuildRefCountMap_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>ProcessAndRemoveEntityReferences_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>ProcessAndRemoveEntityReferences_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>RemoveReferencesJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _SingletonEntityQuery_LoadToTargetWorld_3
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036B4440
		Ram Offset 0x1836b5640
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036B44F0
		Ram Offset 0x1836b56f0
		Virtual Method Slot: 13

	Method: StripEntitiesWithComponent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x036B5AB0
		Ram Offset 0x1836b6cb0
		Virtual Method Slot: 65535

	Method: StripEmptyEntities:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x036B4CC0
		Ram Offset 0x1836b5ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: removedReferenceCount
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: removedEntityCount
			Type: System.Int32
			Default Value: 
	Method: ProcessAndRemoveEntityReferences:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x036B4530
		Ram Offset 0x1836b5730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: acceptedComponentRefs
			Type: Unity.Collections.NativeHashSet`1<Unity.Entities.ComponentType>
			Default Value: 
		Parameter 1:
			Name: blockingRefCounts
			Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity, System.Int32>
			Default Value: 
		Parameter 2:
			Name: blockedByPointersToChilds
			Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity, ProjectM.Shared.Systems.StripEntityFromWorldSystem/BlockingChildPointerComponents>
			Default Value: 
		Parameter 3:
			Name: allEntityReferences
			Type: Unity.Collections.NativeList`1<ProjectM.SLSEntityRemapping/EntityReference>
			Default Value: 
		Parameter 4:
			Name: removedReferenceCount
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: entitiesToDestroy
			Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
			Default Value: 
	Method: UpdatePotentiallyRemovableStatus:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x036B6490
		Ram Offset 0x1836b7690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: potentiallyRemovableEntities
			Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity, ProjectM.Shared.Systems.StripEntityFromWorldSystem/BlockingChildPointerComponents>
			Default Value: 
		Parameter 1:
			Name: refCounts
			Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity, System.Int32>
			Default Value: 
		Parameter 2:
			Name: newRemovableEntities
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: removedPointerComponentFlag
			Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/BlockingChildPointerComponents
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036B65A0
		Ram Offset 0x1836b77a0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x036B39C0
		Ram Offset 0x1836b4bc0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForStripEntitiesWithComponent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x036B61D0
		Ram Offset 0x1836b73d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForStripEntitiesWithComponent_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x036B6330
		Ram Offset 0x1836b7530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForStripEmptyEntities_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x036B6070
		Ram Offset 0x1836b7270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForProcessAndRemoveEntityReferences_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x036B5F10
		Ram Offset 0x1836b7110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_StripEntitiesWithComponent_LambdaJob0_RunWithoutJobSystem_00000088$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036B3920
		Ram Offset 0x1836b4b20
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_StripEntitiesWithComponent_LambdaJob1_RunWithoutJobSystem_00000091$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036B3970
		Ram Offset 0x1836b4b70
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_StripEmptyEntities_LambdaJob0_RunWithoutJobSystem_00000099$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036B3880
		Ram Offset 0x1836b4a80
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_StripEmptyEntities_LambdaJob1_RunWithoutJobSystem_000000A0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036B38D0
		Ram Offset 0x1836b4ad0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_BuildRefCountMap_RunWithoutJobSystem_000000A8$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036B3790
		Ram Offset 0x1836b4990
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1_RunWithoutJobSystem_000000AF$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036B37E0
		Ram Offset 0x1836b49e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RemoveReferencesJob_RunWithoutJobSystem_000000B7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036B3830
		Ram Offset 0x1836b4a30
		Virtual Method Slot: 65535
