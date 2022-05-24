Type: ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem/<>c__DisplayClass6_0
		ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TilePolygons
		Type: ProjectM.Tiles.TileMapCollisionMath/TilePolygons
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x90
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x026F1C50
		Ram Offset 0x1826f2e50
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01F96B50
		Ram Offset 0x181f97d50
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x026F1D60
		Ram Offset 0x1826f2f60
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
		File Offset 0x026F1A40
		Ram Offset 0x1826f2c40
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x026F21E0
		Ram Offset 0x1826f33e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 