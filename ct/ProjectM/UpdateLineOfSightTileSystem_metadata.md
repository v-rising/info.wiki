Type: ProjectM.UpdateLineOfSightTileSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UpdateLineOfSightTileSystem/UpdateLineOfSight

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TileModelSpatialLookupMap
		Type: ProjectM.Tiles.TileModelSpatialLookupMap
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _DirtyTileBoundsManager
		Type: ProjectM.DirtyTileBoundsManager
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CurrentChunkLayerTracker
		Type: Unity.Collections.NativeArray`1<ProjectM.Tiles.TileModelLayerEnum>
		Offset in Defining Type: 0x30
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DCE480
		Ram Offset 0x181dcf680
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DCE5A0
		Ram Offset 0x181dcf7a0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DCE5E0
		Ram Offset 0x181dcf7e0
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
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
