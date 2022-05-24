Type: ProjectM.FlyLastValidPositionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.FlyLastValidPositionSystem/<>c__DisplayClass5_0
		ProjectM.FlyLastValidPositionSystem/ProjectM.<>c__DisplayClass_FlyLastValidPositionSystem

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _TilePolygons
		Type: ProjectM.Tiles.TileMapCollisionMath/TilePolygons
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>FlyLastValidPositionSystem_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>FlyLastValidPositionSystem_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x98
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029D4F00
		Ram Offset 0x1829d6100
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029D5060
		Ram Offset 0x1829d6260
		Virtual Method Slot: 13

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029D5010
		Ram Offset 0x1829d6210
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
		File Offset 0x029D4C90
		Ram Offset 0x1829d5e90
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForFlyLastValidPositionSystem_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029D5610
		Ram Offset 0x1829d6810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_FlyLastValidPositionSystem_RunWithoutJobSystem_0000074B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D4C40
		Ram Offset 0x1829d5e40
		Virtual Method Slot: 65535
