Type: ProjectM.CastleBuilding.RoomUtility:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.CastleBuilding.RoomUtility/ScanStructureGetters
		ProjectM.CastleBuilding.RoomUtility/NeighbourFloorsResult

	Method: FindAllConnectedRoomsForRoom:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A0B4E0
		Ram Offset 0x184a0c0e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: roomEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: exploredFloors
			Type: Unity.Collections.NativeHashSet`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: exploredRooms
			Type: Unity.Collections.NativeHashSet`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: getRoomFloors
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleRoomFloorsBuffer>
			Default Value: 
		Parameter 4:
			Name: getters
			Type: ProjectM.CastleBuilding.RoomUtility/ScanStructureGetters
			Default Value: 
	Method: FindAllConnectedRoomsForFloor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A0B250
		Ram Offset 0x184a0be50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentFloor
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: exploredFloors
			Type: Unity.Collections.NativeHashSet`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: exploredRooms
			Type: Unity.Collections.NativeHashSet`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: getters
			Type: ProjectM.CastleBuilding.RoomUtility/ScanStructureGetters
			Default Value: 
	Method: AddWallsForFloor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A0AEC0
		Ram Offset 0x184a0bac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: floor
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: walls
			Type: Unity.Collections.NativeHashSet`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: getCastleFloor
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
			Default Value: 
		Parameter 3:
			Name: getCastleWall
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall>
			Default Value: 
	Method: TryGetFloorAtTile:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A0BA60
		Ram Offset 0x184a0c660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spatialLookupParams
			Type: ProjectM.Tiles.SpatialLookupParams
			Default Value: 
		Parameter 1:
			Name: getCastleFloor
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
			Default Value: 
		Parameter 2:
			Name: getTilePosition
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition>
			Default Value: 
		Parameter 3:
			Name: getTileData
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData>
			Default Value: 
		Parameter 4:
			Name: worldTile
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 5:
			Name: floorEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetSpeedBonusAtTile:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A0BF60
		Ram Offset 0x184a0cb60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spatialLookupParams
			Type: ProjectM.Tiles.SpatialLookupParams
			Default Value: 
		Parameter 1:
			Name: getCastleFloor
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
			Default Value: 
		Parameter 2:
			Name: getTilePosition
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition>
			Default Value: 
		Parameter 3:
			Name: getTileData
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData>
			Default Value: 
		Parameter 4:
			Name: getPavementBonusSource
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.PavementBonusSource>
			Default Value: 
		Parameter 5:
			Name: getAttachToParentsBufer
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer>
			Default Value: 
		Parameter 6:
			Name: worldTile
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 7:
			Name: bonusEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetBoundsForFloorNeighbours:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x04A0B6A0
		Ram Offset 0x184a0c2a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tilePosition
			Type: ProjectM.TilePosition
			Default Value: 
		Parameter 1:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
	Method: GetNeighbourFloors:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.RoomUtility/NeighbourFloorsResult>
		File Offset 0x04A0B770
		Ram Offset 0x184a0c370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tilePosition
			Type: ProjectM.TilePosition
			Default Value: 
		Parameter 1:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 2:
			Name: includeCenter
			Type: System.Boolean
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
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: FilterNeighbourFloors:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.RoomUtility/NeighbourFloorsResult>
		File Offset 0x04A0B050
		Ram Offset 0x184a0bc50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileModels
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: tilePosition
			Type: ProjectM.TilePosition
			Default Value: 
		Parameter 2:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 3:
			Name: includeCenter
			Type: System.Boolean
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
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: TryGetFloorNeighbour:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A0BD10
		Ram Offset 0x184a0c910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceFloorTile
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: potentialFloorNeighbour
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: includeCenter
			Type: System.Boolean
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