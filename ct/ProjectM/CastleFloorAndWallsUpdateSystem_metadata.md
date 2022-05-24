Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleAddedFloorEventsJob
		ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleRemovedFloorEventsJob
		ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleMovedFloorEventsJob
		ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleAddedWallEventsJob
		ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleRemovedWallEventsJob
		ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleMovedWallEventsJob

	Field: _AddedFloorsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _MovedFloorsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _RemovedFloorsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _AddedWallsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _MovedWallsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _RemovedWallsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _TileModelSpatialLookupMap
		Type: ProjectM.Tiles.TileModelSpatialLookupMap
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _IsServer
		Type: System.Boolean
		Offset in Defining Type: 0x80
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023D8620
		Ram Offset 0x1823d9820
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023D8A50
		Ram Offset 0x1823d9c50
		Virtual Method Slot: 13

	Method: GetBoundsForWalls:
		Accessibility: Private
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x023D8550
		Ram Offset 0x1823d9750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: floorTile
			Type: ProjectM.TilePosition
			Default Value: 
		Parameter 1:
			Name: floorPivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
	Method: TryGetWall:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x023D98E0
		Ram Offset 0x1823daae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: floorTilePosition
			Type: ProjectM.TilePosition
			Default Value: 
		Parameter 1:
			Name: floorTilePivot
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 2:
			Name: potentialWall
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: getCastleWall
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall>
			Default Value: 
		Parameter 4:
			Name: getTilePosition
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition>
			Default Value: 
		Parameter 5:
			Name: getTileData
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData>
			Default Value: 
		Parameter 6:
			Name: cardinalDirection
			Type: ProjectM.CastleBuilding.CardinalDirection
			Default Value: 
	Method: TryGetFloorForWall:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x023D9650
		Ram Offset 0x1823da850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: wallTilePosition
			Type: ProjectM.TilePosition
			Default Value: 
		Parameter 1:
			Name: wallPivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 2:
			Name: potentialFloor
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: getCastleFloor
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
			Default Value: 
		Parameter 4:
			Name: getTilePosition
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition>
			Default Value: 
		Parameter 5:
			Name: getTileData
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData>
			Default Value: 
		Parameter 6:
			Name: cardinalDirection
			Type: ProjectM.CastleBuilding.CardinalDirection
			Default Value: 
	Method: UpdateNeighbourFloors:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023DA830
		Ram Offset 0x1823dba30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: floor
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: tile
			Type: ProjectM.TilePosition
			Default Value: 
		Parameter 2:
			Name: getCastleFloor
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
			Default Value: 
		Parameter 3:
			Name: getTilePosition
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition>
			Default Value: 
		Parameter 4:
			Name: getTileData
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData>
			Default Value: 
		Parameter 5:
			Name: spatialLookupParams
			Type: ProjectM.Tiles.SpatialLookupParams
			Default Value: 
		Parameter 6:
			Name: clearFloorEntities
			Type: System.Boolean
			Default Value: 
	Method: UpdateFloorWallsForFloor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023D9B20
		Ram Offset 0x1823dad20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: floor
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: floorTilePosition
			Type: ProjectM.TilePosition
			Default Value: 
		Parameter 2:
			Name: getCastleWall
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall>
			Default Value: 
		Parameter 3:
			Name: getCastleFloor
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
			Default Value: 
		Parameter 4:
			Name: getTilePosition
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition>
			Default Value: 
		Parameter 5:
			Name: getTileData
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData>
			Default Value: 
		Parameter 6:
			Name: spatialLookupParams
			Type: ProjectM.Tiles.SpatialLookupParams
			Default Value: 
		Parameter 7:
			Name: clearFloorEntities
			Type: System.Boolean
			Default Value: 
	Method: UpdateFloorWallsForWall:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023DA1D0
		Ram Offset 0x1823db3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: wall
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: wallTilePosition
			Type: ProjectM.TilePosition
			Default Value: 
		Parameter 2:
			Name: wallPivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 3:
			Name: getCastleWall
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall>
			Default Value: 
		Parameter 4:
			Name: getCastleFloor
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
			Default Value: 
		Parameter 5:
			Name: getTilePosition
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition>
			Default Value: 
		Parameter 6:
			Name: getTileData
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData>
			Default Value: 
		Parameter 7:
			Name: spatialLookupParams
			Type: ProjectM.Tiles.SpatialLookupParams
			Default Value: 
	Method: CleanupNeighbourFloorsForFloor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023D8070
		Ram Offset 0x1823d9270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: floor
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: getCastleFloor
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
			Default Value: 
	Method: CleanupWallsForFloor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023D82E0
		Ram Offset 0x1823d94e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: floor
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: getCastleFloor
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
			Default Value: 
		Parameter 2:
			Name: getCastleWall
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall>
			Default Value: 
	Method: CleanupFloorsForWall:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023D7DD0
		Ram Offset 0x1823d8fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: wall
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: getCastleFloor
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
			Default Value: 
		Parameter 2:
			Name: getCastleWall
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall>
			Default Value: 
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
