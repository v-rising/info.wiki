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
		File Offset 0x00B8EBF0
		Ram Offset 0x180b8f7f0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00B8EC90
		Ram Offset 0x180b8f890
		Virtual Method Slot: 13

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00B8EC80
		Ram Offset 0x180b8f880
		Virtual Method Slot: 9

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00B8EAE0
		Ram Offset 0x180b8f6e0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSetupTravels_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00B8EFD0
		Ram Offset 0x180b8fbd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_SetupTravels_RunWithoutJobSystem_0000058C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00B8EA90
		Ram Offset 0x180b8f690
		Virtual Method Slot: 65535
