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
		File Offset 0x04B17B00
		Ram Offset 0x184b18700
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B17C60
		Ram Offset 0x184b18860
		Virtual Method Slot: 13

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B17C10
		Ram Offset 0x184b18810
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
		File Offset 0x04B17890
		Ram Offset 0x184b18490
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForFlyLastValidPositionSystem_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B18210
		Ram Offset 0x184b18e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_FlyLastValidPositionSystem_RunWithoutJobSystem_0000074B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B17840
		Ram Offset 0x184b18440
		Virtual Method Slot: 65535
