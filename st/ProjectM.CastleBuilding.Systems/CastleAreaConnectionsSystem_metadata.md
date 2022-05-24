Type: ProjectM.CastleBuilding.CastleAreaConnectionsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.CastleBuilding.CastleAreaConnectionsSystem/HandledEvent
		ProjectM.CastleBuilding.CastleAreaConnectionsSystem/<>c__DisplayClass6_0
		ProjectM.CastleBuilding.CastleAreaConnectionsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_CastleAreaConnectionsJob

	Field: DebugLog
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CastleAreasTeamsSystem
		Type: ProjectM.CastleBuilding.CastleAreasTeamsSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _TileModelSpatialLookupMap
		Type: ProjectM.Tiles.TileModelSpatialLookupMap
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>CastleAreaConnectionsJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>CastleAreaConnectionsJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BDA410
		Ram Offset 0x184bdb010
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BDA4E0
		Ram Offset 0x184bdb0e0
		Virtual Method Slot: 13

	Method: TryGetCastleAreaFromTerrainChunk:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04BDAE00
		Ram Offset 0x184bdba00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tilePosition
			Type: ProjectM.TilePosition
			Default Value: 
		Parameter 1:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
		Parameter 2:
			Name: getControllableAreaIdBuffer
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ControllableAreaIdBuffer>
			Default Value: 
		Parameter 3:
			Name: castleArea
			Type: ProjectM.CastleBuilding.CastleArea
			Default Value: 
	Method: TryGetCastleAreaFromTerrainChunkScene:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04BDA990
		Ram Offset 0x184bdb590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileModelPosition
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
		Parameter 2:
			Name: getControllableAreaIdBuffer
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ControllableAreaIdBuffer>
			Default Value: 
		Parameter 3:
			Name: sceneType
			Type: ProjectM.Terrain.ChunkSceneType
			Default Value: 
		Parameter 4:
			Name: castleArea
			Type: ProjectM.CastleBuilding.CastleArea
			Default Value: 
	Method: TryGetCastleAreaFromTileModels:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04BDAEE0
		Ram Offset 0x184bdbae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tilePosition
			Type: ProjectM.TilePosition
			Default Value: 
		Parameter 1:
			Name: tileBounds
			Type: ProjectM.TileBounds
			Default Value: 
		Parameter 2:
			Name: spatialCastleAreaLookupParams
			Type: ProjectM.Tiles.SpatialLookupParams
			Default Value: 
		Parameter 3:
			Name: mergedCastleAreasJobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedCastleAreasJobData
			Default Value: 
		Parameter 4:
			Name: castleArea
			Type: ProjectM.CastleBuilding.CastleArea
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04BDA330
		Ram Offset 0x184bdaf30
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCastleAreaConnectionsJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04BDB2D0
		Ram Offset 0x184bdbed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 