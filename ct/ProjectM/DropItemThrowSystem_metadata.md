Type: ProjectM.DropItemThrowSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.DropItemThrowSystem/DropItem
		ProjectM.DropItemThrowSystem/<>c__DisplayClass11_0
		ProjectM.DropItemThrowSystem/ProjectM.<>c__DisplayClass_CreateDropItemThrowsJob

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _TilePolygons
		Type: ProjectM.Tiles.TileMapCollisionMath/TilePolygons
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _EventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>CreateDropItemThrowsJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>CreateDropItemThrowsJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x024F0F20
		Ram Offset 0x1824f2120
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x024F10F0
		Ram Offset 0x1824f22f0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x024F1140
		Ram Offset 0x1824f2340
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
		File Offset 0x024F0CE0
		Ram Offset 0x1824f1ee0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCreateDropItemThrowsJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x024F1790
		Ram Offset 0x1824f2990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CreateDropItemThrowsJob_RunWithoutJobSystem_00000BEA$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024F0C90
		Ram Offset 0x1824f1e90
		Virtual Method Slot: 65535
