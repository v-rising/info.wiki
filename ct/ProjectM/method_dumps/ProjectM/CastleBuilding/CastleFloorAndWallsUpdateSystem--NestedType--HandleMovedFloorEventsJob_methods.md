Type: HandleMovedFloorEventsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleMovedFloorEventsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> entityEventType = this.EntityEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> nativeArray2 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> updatedEventType = this.UpdatedEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> nativeArray3 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		ulong local12 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		    local6 -= local9

		    this.HandleMovedFloor()
		    local12 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleMovedFloorEventsJob
	System.Void HandleMovedFloor(Unity.Entities.Entity& eventEntity, ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>& entityEvent, ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>& updatedEvent)

		T item = .Item
		  = .
		  = .
		  = .

		.AddComponent<ProjectM.CastleBuilding.CastleFloorPreviousData>()
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor = this.GetCastleFloor
		Unity.Entities.LookupCache m_Cache = this.GetCastleFloor.m_Cache

		ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem.CleanupNeighbourFloorsForFloor()
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall> getCastleWall = this.GetCastleWall
		Unity.Entities.LookupCache m_Cache2 = this.GetCastleWall.m_Cache

		ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem.CleanupWallsForFloor()
		  = updatedEvent.
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition = this.GetTilePosition
		Unity.Entities.LookupCache m_Cache3 = this.GetTilePosition.m_Cache
		ulong local23 = 0

		ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem.UpdateNeighbourFloors()
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor2 = this.GetCastleFloor
		Unity.Entities.LookupCache m_Cache4 = this.GetCastleFloor.m_Cache

		ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem.UpdateFloorWallsForFloor()
		return


