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
		File Offset 0x01E2A920
		Ram Offset 0x181e2bb20
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E2AB40
		Ram Offset 0x181e2bd40
		Virtual Method Slot: 9

	Method: OnCreateSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 14

	Method: OnDestroySystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 15

	Method: UpdateSpawnChainTransitions:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E2B7D0
		Ram Offset 0x181e2c9d0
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
		File Offset 0x01E2AEC0
		Ram Offset 0x181e2c0c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transitions
			Type: Unity.Collections.NativeList`1<ProjectM.SpawnChainTransitionSystem/SpawnChainTransitionDebugInfo>
			Default Value: 
	Method: GetPrefabName:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x01E2A360
		Ram Offset 0x181e2b560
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
		File Offset 0x01E2B2C0
		Ram Offset 0x181e2c4c0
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
		File Offset 0x01E29E30
		Ram Offset 0x181e2b030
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01E2A6E0
		Ram Offset 0x181e2b8e0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForEnqueueTransitionEvents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E2B670
		Ram Offset 0x181e2c870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_EnqueueTransitionEvents_RunWithoutJobSystem_000018AA$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E2A690
		Ram Offset 0x181e2b890
		Virtual Method Slot: 65535
