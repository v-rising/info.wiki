Type: HandleAddedFloorEventsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleAddedFloorEventsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> nativeArray = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> addedEventType = this.AddedEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> nativeArray2 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		      = .

		    this.HandleAddedFloor()
		    local10 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleAddedFloorEventsJob
	System.Void HandleAddedFloor(ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>& entityEvent, ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>& addedEvent)
		  = addedEvent.
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData = this.GetTileData
		Unity.Entities.LookupCache m_Cache = this.GetTileData.m_Cache

		ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem.UpdateNeighbourFloors()
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor = this.GetCastleFloor
		Unity.Entities.LookupCache m_Cache2 = this.GetCastleFloor.m_Cache

		ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem.UpdateFloorWallsForFloor()
		return


