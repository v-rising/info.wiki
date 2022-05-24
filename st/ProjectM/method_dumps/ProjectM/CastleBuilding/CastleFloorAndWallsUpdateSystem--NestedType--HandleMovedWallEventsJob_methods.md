Type: HandleMovedWallEventsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleMovedWallEventsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> entityEventType = this.EntityEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> nativeArray2 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> updatedEventType = this.UpdatedEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> nativeArray3 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()
		ulong local12 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		    local6 -= local9

		    this.HandleMovedWall()
		    local12 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem/HandleMovedWallEventsJob
	System.Void HandleMovedWall(Unity.Entities.Entity& eventEntity, ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>& entityEvent, ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>& updatedEvent)

		T item = .Item
		  = .

		.AddComponent<ProjectM.CastleBuilding.CastleWallPreviousData>()
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall> getCastleWall = this.GetCastleWall
		Unity.Entities.LookupCache m_Cache = this.GetCastleWall.m_Cache

		ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem.CleanupFloorsForWall()
		  = updatedEvent.

		ProjectM.TileData item2 = .Item

		ProjectM.TileBlob value = .Value
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> getTilePosition = this.GetTilePosition
		Unity.Entities.LookupCache m_Cache2 = this.GetTilePosition.m_Cache
		System.Single single = value.PivotSettings.CustomPivotPoint.y

		ProjectM.CastleBuilding.CastleFloorAndWallsUpdateSystem.UpdateFloorWallsForWall()
		return


