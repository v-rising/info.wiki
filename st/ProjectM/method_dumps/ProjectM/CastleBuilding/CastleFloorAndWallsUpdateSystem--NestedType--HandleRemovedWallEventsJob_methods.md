Type: HandleRemovedWallEventsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleRemovedWallEventsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> entityEventType = this.EntityEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> nativeArray2 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> removedEventType = this.RemovedEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> nativeArray3 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()
		ulong local12 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		    local6 -= local10

		    this.HandleRemovedWall()
		    local12 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleRemovedWallEventsJob
	System.Void HandleRemovedWall(Unity.Entities.Entity& eventEntity, ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>& entityEvent, ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>& removedEvent)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    T item = .Item
		      = .

		    .AddComponent<ProjectM.CastleBuilding.CastleWallPreviousData>()
		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall> getCastleWall = this.GetCastleWall
		    Unity.Entities.LookupCache m_Cache = this.GetCastleWall.m_Cache
		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> getCastleFloor = this.GetCastleFloor
		    Unity.Entities.LookupCache m_Cache2 = this.GetCastleFloor.m_Cache

		    ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem.CleanupFloorsForWall()
		endif
        
		return


