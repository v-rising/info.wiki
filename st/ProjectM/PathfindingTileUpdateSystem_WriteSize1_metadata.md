Type: ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteSize1:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteSize1/UpdatePathfindingTilesJob

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _DirtyTileBoundsManager
		Type: ProjectM.DirtyTileBoundsManager
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _TileModelSpatialLookupMap
		Type: ProjectM.Tiles.TileModelSpatialLookupMap
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _DirtyWorldBoundEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _WrittenTiles
		Type: Unity.Collections.NativeArray`1<System.Boolean>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _CurrentChunkLayerTracker
		Type: Unity.Collections.NativeArray`1<ProjectM.Tiles.TileModelLayerEnum>
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B6A960
		Ram Offset 0x184b6b560
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B6AAD0
		Ram Offset 0x184b6b6d0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B6AB30
		Ram Offset 0x184b6b730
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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
