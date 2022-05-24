Type: ProjectM.TravelToTargetSpawnSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.TravelToTargetSpawnSystem/<>c__DisplayClass3_0
		ProjectM.TravelToTargetSpawnSystem/ProjectM.<>c__DisplayClass_SetupTravels

	Field: _TilePolygons
		Type: ProjectM.Tiles.TileMapCollisionMath/TilePolygons
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>SetupTravels_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>SetupTravels_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022A34B0
		Ram Offset 0x1822a46b0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022A3550
		Ram Offset 0x1822a4750
		Virtual Method Slot: 13

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022A3540
		Ram Offset 0x1822a4740
		Virtual Method Slot: 9

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x022A33A0
		Ram Offset 0x1822a45a0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSetupTravels_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022A3890
		Ram Offset 0x1822a4a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_SetupTravels_RunWithoutJobSystem_0000058C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022A3350
		Ram Offset 0x1822a4550
		Virtual Method Slot: 65535
