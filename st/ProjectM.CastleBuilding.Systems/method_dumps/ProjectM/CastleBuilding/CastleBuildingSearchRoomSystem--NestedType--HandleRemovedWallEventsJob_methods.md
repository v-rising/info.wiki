Type: HandleRemovedWallEventsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleRemovedWallEventsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> removedEventType = this.RemovedEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> nativeArray2 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    this.HandleRemovedWall()
		    local10 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleRemovedWallEventsJob
	System.Void HandleRemovedWall(Unity.Entities.Entity& eventEntity, ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>& removedEvent)

		T item = .Item
		  = .
		Unity.Collections.NativeList`1<Unity.Entities.Entity> floorsScanQueue = this.FloorsScanQueue

		ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem.AddNeighboursToQueue()
		return


