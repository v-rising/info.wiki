Type: HandleAddedWallEventsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleAddedWallEventsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> nativeArray = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> addedEventType = this.AddedEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> nativeArray2 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    this.HandleAddedWall()
		    local10 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleAddedWallEventsJob
	System.Void HandleAddedWall(ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>& entityEvent, ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>& addedEvent)

		T item = .Item
		  = .
		Unity.Collections.NativeList`1<Unity.Entities.Entity> floorsScanQueue = this.FloorsScanQueue

		ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem.AddNeighboursToQueue()
		return


