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
		File Offset 0x023E47C0
		Ram Offset 0x1823e59c0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023E4C40
		Ram Offset 0x1823e5e40
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023E4D10
		Ram Offset 0x1823e5f10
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
		File Offset 0x023E4580
		Ram Offset 0x1823e5780
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForChunkMapZoneSpawnOnLoad_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x023E5020
		Ram Offset 0x1823e6220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_ChunkMapZoneSpawnOnLoad_RunWithoutJobSystem_00002592$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023E4530
		Ram Offset 0x1823e5730
		Virtual Method Slot: 65535
