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
		File Offset 0x01BE67A0
		Ram Offset 0x181be73a0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BE6850
		Ram Offset 0x181be7450
		Virtual Method Slot: 13

	Method: StripEntitiesWithComponent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BE7E10
		Ram Offset 0x181be8a10
		Virtual Method Slot: 65535

	Method: StripEmptyEntities:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BE7020
		Ram Offset 0x181be7c20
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
		File Offset 0x01BE6890
		Ram Offset 0x181be7490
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
		File Offset 0x01BE87F0
		Ram Offset 0x181be93f0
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
		File Offset 0x01BE8900
		Ram Offset 0x181be9500
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01BE5D20
		Ram Offset 0x181be6920
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForStripEntitiesWithComponent_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01BE8530
		Ram Offset 0x181be9130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForStripEntitiesWithComponent_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01BE8690
		Ram Offset 0x181be9290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForStripEmptyEntities_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01BE83D0
		Ram Offset 0x181be8fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForProcessAndRemoveEntityReferences_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01BE8270
		Ram Offset 0x181be8e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_StripEntitiesWithComponent_LambdaJob0_RunWithoutJobSystem_00000088$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BE5C80
		Ram Offset 0x181be6880
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_StripEntitiesWithComponent_LambdaJob1_RunWithoutJobSystem_00000091$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BE5CD0
		Ram Offset 0x181be68d0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_StripEmptyEntities_LambdaJob0_RunWithoutJobSystem_00000099$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BE5BE0
		Ram Offset 0x181be67e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_StripEmptyEntities_LambdaJob1_RunWithoutJobSystem_000000A0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BE5C30
		Ram Offset 0x181be6830
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_BuildRefCountMap_RunWithoutJobSystem_000000A8$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BE5AF0
		Ram Offset 0x181be66f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1_RunWithoutJobSystem_000000AF$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BE5B40
		Ram Offset 0x181be6740
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RemoveReferencesJob_RunWithoutJobSystem_000000B7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BE5B90
		Ram Offset 0x181be6790
		Virtual Method Slot: 65535
