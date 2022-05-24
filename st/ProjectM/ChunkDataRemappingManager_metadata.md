Type: ProjectM.ChunkDataRemappingManager:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ChunkDataRemappingManager/<>c__DisplayClass10_0
		ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _ReplacedDropTablesByChunk
		Type: Unity.Collections.NativeHashMap`2<ProjectM.ChunkRemapping`1<ProjectM.PrefabGUID>,ProjectM.PrefabGUID>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ReplacedRandomizedSpawnChainsByChunk
		Type: Unity.Collections.NativeHashMap`2<ProjectM.ChunkRemapping`1<ProjectM.PrefabGUID>,ProjectM.PrefabGUID>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ReplacedMapIconNamesByChunk
		Type: Unity.Collections.NativeHashMap`2<ProjectM.ChunkRemapping`1<StunLocalization.LocalizationKey>,StunLocalization.LocalizationKey>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _MapIconNamesReplaced
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _SingletonEntityQuery_WorldAssetSingleton_11
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Method: GetDropTableByChunkLookup:
		Accessibility: Public
		Return Type: ProjectM.ChunkRemappingLookup`1<ProjectM.PrefabGUID>
		File Offset 0x049B2690
		Ram Offset 0x1849b3290
		Virtual Method Slot: 65535

	Method: GetRandomizedSpawnChainByChunkLookup:
		Accessibility: Public
		Return Type: ProjectM.ChunkRemappingLookup`1<ProjectM.PrefabGUID>
		File Offset 0x049B2730
		Ram Offset 0x1849b3330
		Virtual Method Slot: 65535

	Method: GetMapIconNameByChunkLookup:
		Accessibility: Public
		Return Type: ProjectM.ChunkRemappingLookup`1<StunLocalization.LocalizationKey>
		File Offset 0x049B26E0
		Ram Offset 0x1849b32e0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049B2A70
		Ram Offset 0x1849b3670
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049B2B80
		Ram Offset 0x1849b3780
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049B2BF0
		Ram Offset 0x1849b37f0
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
		File Offset 0x049B27D0
		Ram Offset 0x1849b33d0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x049B3140
		Ram Offset 0x1849b3d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000B3F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B2780
		Ram Offset 0x1849b3380
		Virtual Method Slot: 65535
