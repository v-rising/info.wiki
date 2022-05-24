Type: ProjectM.SubScenePrefabSpawnerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.SubScenePrefabSpawnerSystem/<>c__DisplayClass9_0
		ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs
		ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _NetworkedQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _SpawnChainQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _NeutralTeam
		Type: SingletonAccessor`1<ProjectM.NeutralTeam>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ServerTime
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _RequiredPrefabs
		Type: Unity.Collections.NativeList`1<ProjectM.PrefabGUID>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>SpawnNetworkedSubScenePrefabs_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>SpawnNetworkedSubScenePrefabs_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>SpawnSpawnChainSubScenePrefabs_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>SpawnSpawnChainSubScenePrefabs_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C22A90
		Ram Offset 0x182c23c90
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C22BD0
		Ram Offset 0x182c23dd0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C22C50
		Ram Offset 0x182c23e50
		Virtual Method Slot: 13

	Method: ConvertNetworkedPrefabsOnDemand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: FindRequiredNetworkedChildrenRecursively:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C223B0
		Ram Offset 0x182c235b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: requiredPrefabs
			Type: Unity.Collections.NativeList`1<ProjectM.PrefabGUID>
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: getNetworkedPrefabChildren
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.NetworkedPrefabChildren>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02C22610
		Ram Offset 0x182c23810
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSpawnNetworkedSubScenePrefabs_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02C230D0
		Ram Offset 0x182c242d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSpawnSpawnChainSubScenePrefabs_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02C23260
		Ram Offset 0x182c24460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_SpawnNetworkedSubScenePrefabs_RunWithoutJobSystem_00001B68$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C22570
		Ram Offset 0x182c23770
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs_RunWithoutJobSystem_00001B71$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C225C0
		Ram Offset 0x182c237c0
		Virtual Method Slot: 65535
