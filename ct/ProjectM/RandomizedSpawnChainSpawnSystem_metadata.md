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
		File Offset 0x028FE450
		Ram Offset 0x1828ff650
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028FE4B0
		Ram Offset 0x1828ff6b0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x028FE120
		Ram Offset 0x1828ff320
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForRandomizedSpawnChain_SpawnJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x028FE7E0
		Ram Offset 0x1828ff9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRandomizedSpawnChains_HandleSpawnedChild_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x028FE9E0
		Ram Offset 0x1828ffbe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_RandomizedSpawnChain_SpawnJob_RunWithoutJobSystem_0000182C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028FE080
		Ram Offset 0x1828ff280
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild_RunWithoutJobSystem_00001835$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028FE0D0
		Ram Offset 0x1828ff2d0
		Virtual Method Slot: 65535
