Type: HandleRemovedFloorEventsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleRemovedFloorEventsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> entityEventType = this.EntityEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> nativeArray2 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> removedEventType = this.RemovedEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> nativeArray3 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		ulong local13 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		    local7 -= local11

		    this.HandleRemovedFloor()
		    local13 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleRemovedFloorEventsJob
	System.Void HandleRemovedFloor(Unity.Entities.Entity& eventEntity, ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>& entityEvent, ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>& removedEvent)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    T item = .Item
		      = .
		      = .
		      = .

		    .AddComponent<ProjectM.CastleBuilding.CastleFloorPreviousData>()

		    if (constant19 == 0)

		        .AddComponent<ProjectM.CastleBuilding.RemovedCastleFloor>()
		    endif
            
		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor = this.GetCastleFloor
		    Unity.Entities.LookupCache m_Cache = this.GetCastleFloor.m_Cache

		    ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem.CleanupNeighbourFloorsForFloor()
		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall> getCastleWall = this.GetCastleWall
		    Unity.Entities.LookupCache m_Cache2 = this.GetCastleWall.m_Cache
		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor2 = this.GetCastleFloor
		    Unity.Entities.LookupCache m_Cache3 = this.GetCastleFloor.m_Cache

		    ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem.CleanupWallsForFloor()
		endif
        
		return


