Type: ProjectM.Terrain.ChunkMapZoneSpawnOnLoad:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/<>c__DisplayClass6_0
		ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _RequiredQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _MapZonePrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _SystemOwnedBlobs
		Type: Unity.Collections.NativeList`1<ProjectM.TileData>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>ChunkMapZoneSpawnOnLoad_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>ChunkMapZoneSpawnOnLoad_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049B4150
		Ram Offset 0x1849b4d50
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049B45D0
		Ram Offset 0x1849b51d0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049B46A0
		Ram Offset 0x1849b52a0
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
		File Offset 0x049B3F10
		Ram Offset 0x1849b4b10
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForChunkMapZoneSpawnOnLoad_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x049B49B0
		Ram Offset 0x1849b55b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_ChunkMapZoneSpawnOnLoad_RunWithoutJobSystem_00002592$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B3EC0
		Ram Offset 0x1849b4ac0
		Virtual Method Slot: 65535
