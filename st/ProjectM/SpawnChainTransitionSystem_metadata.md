Type: ProjectM.SpawnChainTransitionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.SpawnChainTransitionSystem/SpawnChainTransitionDebugInfo
		ProjectM.SpawnChainTransitionSystem/TransitionDatas
		ProjectM.SpawnChainTransitionSystem/TransitionResult
		ProjectM.SpawnChainTransitionSystem/TransitionJob
		ProjectM.SpawnChainTransitionSystem/<>c__DisplayClass14_0
		ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_EnqueueTransitionEvents
		ProjectM.SpawnChainTransitionSystem/ProjectM.<>c__DisplayClass_ProcessChainTransitions

	Field: _EventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _LastFrame
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _SpawnChainTransitionResults
		Type: Unity.Collections.NativeList`1<ProjectM.SpawnChainTransitionSystem/SpawnChainTransitionDebugInfo>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ChainsToProcess
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _PlacementSystemData
		Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _SystemName
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _ServerTime
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _SpawnChainDebugEnabled
		Type: SingletonAccessor`1<ProjectM.SpawnChainDebugEnabled>
		Offset in Defining Type: 0x128
		Has Default: False

	Field: <>EnqueueTransitionEvents_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x138
		Has Default: False

	Field: <>EnqueueTransitionEvents_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x148
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047E4D00
		Ram Offset 0x1847e5900
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047E4F20
		Ram Offset 0x1847e5b20
		Virtual Method Slot: 9

	Method: OnCreateSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 14

	Method: OnDestroySystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 15

	Method: UpdateSpawnChainTransitions:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047E5BB0
		Ram Offset 0x1847e67b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: destroyCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
	Method: PrintTransitions:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047E52A0
		Ram Offset 0x1847e5ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transitions
			Type: Unity.Collections.NativeList`1<ProjectM.SpawnChainTransitionSystem/SpawnChainTransitionDebugInfo>
			Default Value: 
	Method: GetPrefabName:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x047E4740
		Ram Offset 0x1847e5340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabCollection
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SpawnChainPrefabInstance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047E56A0
		Ram Offset 0x1847e62a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnChain
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: prefabChainElementIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: translation
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: rotation
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 5:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 6:
			Name: autoChainElementConstants
			Type: System.Nullable`1<ProjectM.AutoChainTransitionConstants>
			Default Value: 
		Parameter 7:
			Name: forwardedAutoChainTransitionSurplus
			Type: System.Double
			Default Value: 
		Parameter 8:
			Name: transitionDatas
			Type: ProjectM.SpawnChainTransitionSystem/TransitionDatas
			Default Value: 
	Method: AttachEssentialSpawnChainInstanceComponents:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047E4210
		Ram Offset 0x1847e4e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnChain
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: spawnChainElementIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: newInstance
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: spawnedPrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 5:
			Name: autoChainElementConstants
			Type: System.Nullable`1<ProjectM.AutoChainTransitionConstants>
			Default Value: 
		Parameter 6:
			Name: forwardedAutoChainTransitionSurplus
			Type: System.Double
			Default Value: 
		Parameter 7:
			Name: transitionDatas
			Type: ProjectM.SpawnChainTransitionSystem/TransitionDatas
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x047E4AC0
		Ram Offset 0x1847e56c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForEnqueueTransitionEvents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x047E5A50
		Ram Offset 0x1847e6650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_EnqueueTransitionEvents_RunWithoutJobSystem_000018AA$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047E4A70
		Ram Offset 0x1847e5670
		Virtual Method Slot: 65535
