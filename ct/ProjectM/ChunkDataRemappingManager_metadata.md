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
		File Offset 0x023E2D00
		Ram Offset 0x1823e3f00
		Virtual Method Slot: 65535

	Method: GetRandomizedSpawnChainByChunkLookup:
		Accessibility: Public
		Return Type: ProjectM.ChunkRemappingLookup`1<ProjectM.PrefabGUID>
		File Offset 0x023E2DA0
		Ram Offset 0x1823e3fa0
		Virtual Method Slot: 65535

	Method: GetMapIconNameByChunkLookup:
		Accessibility: Public
		Return Type: ProjectM.ChunkRemappingLookup`1<StunLocalization.LocalizationKey>
		File Offset 0x023E2D50
		Ram Offset 0x1823e3f50
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023E30E0
		Ram Offset 0x1823e42e0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023E31F0
		Ram Offset 0x1823e43f0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023E3260
		Ram Offset 0x1823e4460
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
		File Offset 0x023E2E40
		Ram Offset 0x1823e4040
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x023E37B0
		Ram Offset 0x1823e49b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000B3F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023E2DF0
		Ram Offset 0x1823e3ff0
		Virtual Method Slot: 65535
