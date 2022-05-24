Type: ProjectM.RandomizedSpawnChainSpawnSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.RandomizedSpawnChainSpawnSystem/<>c__DisplayClass2_0
		ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob
		ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild

	Field: _ChunkDataRemappingManager
		Type: ProjectM.ChunkDataRemappingManager
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>RandomizedSpawnChain_SpawnJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>RandomizedSpawnChain_SpawnJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>RandomizedSpawnChains_HandleSpawnedChild_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>RandomizedSpawnChains_HandleSpawnedChild_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049F6B50
		Ram Offset 0x1849f7750
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049F6BB0
		Ram Offset 0x1849f77b0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x049F6820
		Ram Offset 0x1849f7420
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForRandomizedSpawnChain_SpawnJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x049F6EE0
		Ram Offset 0x1849f7ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRandomizedSpawnChains_HandleSpawnedChild_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x049F70E0
		Ram Offset 0x1849f7ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_RandomizedSpawnChain_SpawnJob_RunWithoutJobSystem_0000182C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049F6780
		Ram Offset 0x1849f7380
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild_RunWithoutJobSystem_00001835$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049F67D0
		Ram Offset 0x1849f73d0
		Virtual Method Slot: 65535
