Type: RoomUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomUtility
	static System.Void FindAllConnectedRoomsForRoom(Unity.Entities.Entity roomEntity, Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> exploredFloors, Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> exploredRooms, Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleRoomFloorsBuffer> getRoomFloors, ProjectM.CastleBuilding.RoomUtility/ScanStructureGetters getters)
		ulong local5 = 0

		System.Boolean boolean = getRoomFloors.HasComponent(roomEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local8 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item2 = .Item
		          = .

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		        ProjectM.CastleBuilding.RoomUtility.FindAllConnectedRoomsForFloor()
		        local8 += 1

		        System.Int32 length2 = .Length
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomUtility
	static System.Void FindAllConnectedRoomsForFloor(Unity.Entities.Entity currentFloor, Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> exploredFloors, Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> exploredRooms, ProjectM.CastleBuilding.RoomUtility/ScanStructureGetters getters)

		System.Boolean boolean = .HasComponent(currentFloor) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = exploredFloors.Add(currentFloor) //(T item)

		    if (boolean2 != False)

		        System.Boolean boolean3 = getters.HasComponent(currentFloor) //(Entity entity)

		        if (boolean3 != False)

		            T item = .Item
		              = .

		            T item2 = .Item
		              = .
		              = .

		            Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		            System.Boolean boolean4 = exploredRooms.Add(syncedEntityOrNull) //(T item)
		            ulong local13 = 0
		              = getters.

		            ProjectM.CastleBuilding.RoomUtility.FindAllConnectedRoomsForFloor()
		              = getters.

		            ProjectM.CastleBuilding.RoomUtility.FindAllConnectedRoomsForFloor()
		              = getters.

		            ProjectM.CastleBuilding.RoomUtility.FindAllConnectedRoomsForFloor()
		              = getters.

		            ProjectM.CastleBuilding.RoomUtility.FindAllConnectedRoomsForFloor()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomUtility
	static System.Void AddWallsForFloor(Unity.Entities.Entity floor, Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> walls, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall> getCastleWall)

		System.Boolean boolean = getCastleFloor.HasComponent(floor) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .
		      = .
		      = .

		    System.Boolean boolean2 = getCastleWall.HasComponent()

		    if (boolean2 != False)

		        System.Boolean boolean3 = walls.Add()
		    endif
            

		    System.Boolean boolean4 = getCastleWall.HasComponent()

		    if (boolean4 == False)
                goto INSN_184A0BBDC
            endif

		    System.Boolean boolean5 = walls.Add()

		    INSN_184A0BBDC:

		    System.Boolean boolean6 = getCastleWall.HasComponent()

		    if (boolean6 == False)
                goto INSN_184A0BC09
            endif

		    System.Boolean boolean7 = walls.Add()

		    INSN_184A0BC09:

		    System.Boolean boolean8 = getCastleWall.HasComponent()

		    if (boolean8 == False)
                goto INSN_184A0BC36
            endif

		    System.Boolean boolean9 = walls.Add()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomUtility
	static System.Boolean TryGetFloorAtTile(ProjectM.Tiles.SpatialLookupParams spatialLookupParams, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData, Unity.Mathematics.int2 worldTile, Unity.Entities.Entity& floorEntity)
		ulong local6 = 0

		..ctor()

		Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = ProjectM.Tiles.TileModelSpatialLookupShared.GetEntities()
		ulong local12 = 0

		[instruction error - managed method being called is null]
		ulong local13 = 0
		local12.m_value = entities

		System.Int32 length = local12.Length

		if (length > 0)

		    Unity.Entities.Entity item = local12.Item

		    System.Boolean boolean = getCastleFloor.HasComponent(item) //(Entity entity)

		    if (boolean != False)

		        System.Boolean boolean2 = getTileData.HasComponent(item) //(Entity entity)

		        if (boolean2 != False)

		            ProjectM.TileData item2 = getTileData.Item

		            ProjectM.TileData item3 = getTileData.Item
		              = item3.

		            ProjectM.TileBlob value = getTileData.Value
		            ulong local21 = 0

		            if ( > local21)

		                ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.CollisionData> item4 = .Item

		                Unity.Mathematics.int2 int2 = ProjectM.Tiles.TileUtility.RotateTilePosition()
		                 += int2
		                int2 += getTilePosition

		                if (constant25 == )

		                    if (constant25 == int2)
                                goto INSN_184A0C8FE
                            endif
		                endif
                        
		                local21 += 1
		            endif
                    
		        endif
                
		        local13 += 1

		        System.Int32 length2 = getCastleFloor.Length
		    endif
            
		    ulong local26 = 0
		    return local26

		    INSN_184A0C8FE:
		    local26.m_value = spatialLookupParams



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomUtility
	static System.Boolean TryGetSpeedBonusAtTile(ProjectM.Tiles.SpatialLookupParams spatialLookupParams, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData, Unity.Entities.ComponentDataFromEntity`1<ProjectM.PavementBonusSource> getPavementBonusSource, Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer> getAttachToParentsBufer, Unity.Mathematics.int2 worldTile, Unity.Entities.Entity& bonusEntity)
		ulong local8 = 0
		ulong local9 = 0

		..ctor()

		Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = ProjectM.Tiles.TileModelSpatialLookupShared.GetEntities()
		ulong local13 = 0

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		if (length > 0)

		    Unity.Entities.Entity item = .Item

		    System.Boolean boolean = .HasComponent(item) //(Entity entity)

		    if (boolean != False)

		        System.Boolean boolean2 = getTileData.HasComponent(item) //(Entity entity)

		        if (boolean2 != False)
                    goto INSN_184A0CCD7
                endif
		    endif
            
		    local9 += 1

		    System.Int32 length2 = .Length
		endif
        
		ulong local20 = 0
		return local20

		INSN_184A0CCD7:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomUtility
	static ProjectM.BoundsMinMax GetBoundsForFloorNeighbours(ProjectM.TilePosition tilePosition, ProjectM.TilePivotSettings pivotSettings)
		System.Single single = pivotSettings.CustomPivotPoint.y

		Unity.Mathematics.int2 sourceTileRespectPivotRotation = ProjectM.Tiles.TileUtility.GetSourceTileRespectPivotRotation()
		ulong local5 = 0
		local7 += 1
		ulong local10 = 0
		tilePosition.Tile = local10
		tilePosition.TileRotation = local10

		[instruction error - managed method being called is null]
		return tilePosition



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomUtility
	static Unity.Collections.NativeList`1<ProjectM.CastleBuilding.RoomUtility/NeighbourFloorsResult> GetNeighbourFloors(ProjectM.TilePosition tilePosition, ProjectM.TilePivotSettings pivotSettings, System.Boolean includeCenter, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData, ProjectM.Tiles.SpatialLookupParams spatialLookupParams, Unity.Collections.Allocator allocator)
		ulong local8 = 0
		  = includeCenter.
		System.Single single = pivotSettings.CustomPivotPoint.y

		Unity.Mathematics.int2 sourceTileRespectPivotRotation = ProjectM.Tiles.TileUtility.GetSourceTileRespectPivotRotation()
		ulong local12 = 0
		sourceTileRespectPivotRotation += 1
		ulong local16 = 0

		[instruction error - managed method being called is null]

		Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = ProjectM.Tiles.TileModelSpatialLookupShared.GetEntities()
		ulong local20 = 0

		..ctor()
		  = includeCenter.

		Unity.Mathematics.int2 sourceTileRespectPivotRotation2 = ProjectM.Tiles.TileUtility.GetSourceTileRespectPivotRotation()

		System.Int32 length = .Length

		if (length > 0)

		    Unity.Entities.Entity item = .Item
		      = local12.

		    System.Boolean boolean = ProjectM.CastleBuilding.RoomUtility.TryGetFloorNeighbour()

		    if (boolean != False)

		        .Add()
		    endif
            
		    local12 += 1

		    System.Int32 length2 = .Length
		endif
        
		tilePosition.Tile = local20
		return tilePosition



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomUtility
	static Unity.Collections.NativeList`1<ProjectM.CastleBuilding.RoomUtility/NeighbourFloorsResult> FilterNeighbourFloors(Unity.Collections.NativeList`1<Unity.Entities.Entity> tileModels, ProjectM.TilePosition tilePosition, ProjectM.TilePivotSettings pivotSettings, System.Boolean includeCenter, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData, Unity.Collections.Allocator allocator)
		ulong local8 = 0

		..ctor()
		  = includeCenter.
		ulong local9 = 0
		System.Single local10 = pivotSettings.CustomPivotPoint.y

		Unity.Mathematics.int2 local11 = ProjectM.Tiles.TileUtility.GetSourceTileRespectPivotRotation()
		ulong local12 = 0

		System.Int32 local13 = tilePosition.Length

		if (local13 > 0)

		    Unity.Entities.Entity local14 = tilePosition.Item



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomUtility
	static System.Boolean TryGetFloorNeighbour(Unity.Mathematics.int2 sourceFloorTile, Unity.Entities.Entity potentialFloorNeighbour, System.Boolean includeCenter, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition, Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData, ProjectM.CastleBuilding.CardinalDirection& cardinalDirection)
		ulong local7 = 0

		System.Boolean boolean = getCastleFloor.HasComponent(potentialFloorNeighbour) //(Entity entity)

		if (boolean != False)

		    ProjectM.CastleBuilding.CastleFloor item = getCastleFloor.Item

		    ProjectM.TileData item2 = getCastleFloor.Item

		    ProjectM.TileBlob value = getCastleFloor.Value

		    Unity.Mathematics.int2 sourceTileRespectPivotRotation = ProjectM.Tiles.TileUtility.GetSourceTileRespectPivotRotation()
		    System.Int32 local16 = sourceFloorTile.x
		    local16 -= sourceTileRespectPivotRotation
		    sourceFloorTile -= sourceTileRespectPivotRotation

		    if (local16 == 10)

		        if (sourceTileRespectPivotRotation == getCastleFloor)
		        else

		            if (local16 == -10)

		                if (sourceTileRespectPivotRotation == getCastleFloor)
		                else

		                    if (local16 == 0)

		                        if (sourceTileRespectPivotRotation == getCastleFloor)
		                            sourceTileRespectPivotRotation.x = local7
		                        else

		                            if (local16 == 0)

		                                if (sourceTileRespectPivotRotation == getCastleFloor)
		                                else
		                                    Unity.Mathematics.int2 zero = Unity.Mathematics.int2.zero

		                                    if (local16 == zero)

		                                        if (sourceTileRespectPivotRotation == zero)
		                                        else
		                                        else
		                                            boolean.m_value = local7
		                                        endif
                                                
		                                        ulong local23 = 0
		                                    endif
                                            
		                                    return local23


